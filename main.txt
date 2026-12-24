
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <winsock2.h>
#include <windows.h>

#pragma comment(lib, "ws2_32.lib")

#define PORT 8080
#define MAX 200
#define SIZE 8192

/* Structure for storing task details using Linked List */
typedef struct Task {
    long long id;
    char title[256];
    char json[SIZE];
    struct Task *next;
} Task;

/* Global variables */
Task *head = NULL;
long long nextId = 1;
CRITICAL_SECTION lock;/*Both the terminal menu and web server can access the same linked list.*/

/* Extract a string value from JSON */
void getString(char *json, char *key, char *out, int size) {
    char search[100];
    sprintf(search, "\"%s\"", key);

    char *p = strstr(json, search);
    out[0] = '\0';

    if (!p) return;

    p = strchr(p, ':');
    if (!p) return;

    p++;

    while (*p && isspace(*p)) p++;

    if (*p != '"') return;

    p++;

    int i = 0;

    while (*p && *p != '"' && i < size - 1)
        out[i++] = *p++;

    out[i] = '\0';
}

/* Extract task ID from JSON */
long long getId(char *json) {
    char *p = strstr(json, "\"id\"");
    return p ? atoll(strchr(p, ':') + 1) : 0;
}

/* Escape special characters */
void escape(char *src, char *dest) {
    int i = 0;

    while (*src && i < 500) {
        if (*src == '"' || *src == '\\')
            dest[i++] = '\\';

        if (*src != '\n' && *src != '\r')
            dest[i++] = *src;

        src++;
    }

    dest[i] = '\0';
}

/* Count total tasks in Linked List */
int countTasks() {
    int n = 0;
    Task *p = head;

    while (p) {
        n++;
        p = p->next;
    }

    return n;
}

/* Search for a task using ID */
Task *findTask(long long id) {
    Task *p = head;

    while (p) {
        if (p->id == id)
            return p;

        p = p->next;
    }

    return NULL;
}

/* Add JSON task to Linked List */
void addJson(char *json) {
    if (countTasks() >= MAX) return;

    Task *t = calloc(1, sizeof(Task));

    if (!t) return;

    strcpy(t->json, json);
    t->id = getId(json);

    getString(json, "title", t->title, sizeof(t->title));

    if (t->id >= nextId)
        nextId = t->id + 1;

    t->next = head;
    head = t;
}

/* Save tasks into file */
void saveTasks() {
    FILE *fp = fopen("data/tasks.db", "w");

    if (!fp) return;

    Task *p = head;

    while (p) {
        fprintf(fp, "%s\n", p->json);
        p = p->next;
    }

    fclose(fp);
}

/* Load existing tasks from file */
void loadTasks() {
    FILE *fp = fopen("data/tasks.db", "r");

    if (!fp) return;

    char line[SIZE];

    while (fgets(line, sizeof(line), fp)) {
        line[strcspn(line, "\r\n")] = 0;

        if (line[0] == '{')
            addJson(line);
    }

    fclose(fp);
}

/* Import tasks received from website */
int importTasks(char *body) {
    Task *newHead = NULL;

    long long largest = 0;
    int count = 0;

    char *p = strchr(body, '[');

    if (!p) return 0;

    p++;

    while (*p && *p != ']' && count < MAX) {

        while (*p && (*p == ',' || isspace(*p)))
            p++;

        if (*p != '{')
            break;

        char object[SIZE];

        int depth = 0;
        int quote = 0;
        int escapeChar = 0;
        int i = 0;

        do {
            char c = *p++;

            if (i < SIZE - 1)
                object[i++] = c;

            if (quote) {
                if (escapeChar)
                    escapeChar = 0;
                else if (c == '\\')
                    escapeChar = 1;
                else if (c == '"')
                    quote = 0;
            }
            else {
                if (c == '"')
                    quote = 1;
                else if (c == '{')
                    depth++;
                else if (c == '}')
                    depth--;
            }

        } while (*p && depth > 0);

        object[i] = '\0';

        if (depth != 0)
            break;

        Task *t = calloc(1, sizeof(Task));

        if (!t)
            break;

        strcpy(t->json, object);

        t->id = getId(object);

        getString(object, "title",
                  t->title, sizeof(t->title));

        if (t->id > largest)
            largest = t->id;

        t->next = newHead;
        newHead = t;

        count++;
    }

    if (count == 0 && strchr(body, '{'))
        return 0;

    while (head) {
        Task *temp = head;
        head = head->next;
        free(temp);
    }

    head = newHead;
    nextId = largest + 1;

    if (nextId < 1)
        nextId = 1;

    saveTasks();

    return 1;
}

/* Add a new task */
void addTask() {
    char title[256], category[80];
    char date[80], time[80];

    char safeTitle[600];
    char safeCategory[200];

    int priority;

    printf("Enter task title: ");
    fgets(title, sizeof(title), stdin);
    title[strcspn(title, "\r\n")] = 0;

    if (!title[0]) {
        printf("Title cannot be empty.\n");
        return;
    }

    printf("Category: ");
    fgets(category, sizeof(category), stdin);
    category[strcspn(category, "\r\n")] = 0;

    printf("Date (YYYY-MM-DD): ");
    fgets(date, sizeof(date), stdin);
    date[strcspn(date, "\r\n")] = 0;

    printf("Time (HH:MM): ");
    fgets(time, sizeof(time), stdin);
    time[strcspn(time, "\r\n")] = 0;

    printf("Priority (1-5): ");

    if (scanf("%d", &priority) != 1) {
        while (getchar() != '\n');

        printf("Invalid priority.\n");
        return;
    }

    while (getchar() != '\n');

    if (priority < 1 || priority > 5) {
        printf("Priority must be 1-5.\n");
        return;
    }

    escape(title, safeTitle);
    escape(category, safeCategory);

    EnterCriticalSection(&lock);

    if (countTasks() >= MAX) {
        printf("Task limit reached.\n");

        LeaveCriticalSection(&lock);
        return;
    }

    char json[SIZE];

    sprintf(json,
        "{\"id\":%lld,\"userId\":\"console\","
        "\"title\":\"%s\",\"category\":\"%s\","
        "\"date\":\"%s\",\"time\":\"%s\","
        "\"priority\":%d,\"completed\":false}",
        nextId, safeTitle, safeCategory,
        date, time, priority);

    addJson(json);
    saveTasks();

    printf("Task added successfully. ID: %lld\n",
           nextId - 1);

    LeaveCriticalSection(&lock);
}

/* Display all tasks */
void displayTasks() {
    EnterCriticalSection(&lock);

    Task *p = head;

    if (!p)
        printf("\nNo tasks available.\n");

    while (p) {
        char date[80], time[80], category[80];

        getString(p->json, "date", date, sizeof(date));
        getString(p->json, "time", time, sizeof(time));
        getString(p->json, "category",
                  category, sizeof(category));

        printf("\nID: %lld\nTitle: %s\nCategory: %s\n",
               p->id, p->title, category);

        printf("Date: %s\nTime: %s\n", date, time);

        printf("Status: %s\n",
            strstr(p->json, "\"completed\":true")
            ? "Completed" : "Pending");

        p = p->next;
    }

    LeaveCriticalSection(&lock);
}

/* Search task using ID */
void searchTask() {
    long long id;

    printf("Enter task ID: ");
    scanf("%lld", &id);

    while (getchar() != '\n');

    EnterCriticalSection(&lock);

    Task *t = findTask(id);

    if (t)
        printf("Task found: %s\n", t->title);
    else
        printf("Task not found.\n");

    LeaveCriticalSection(&lock);
}

/* Update existing task */
void updateTask() {
    long long id;

    char title[256];
    char safe[600];

    int priority;

    printf("Enter task ID: ");
    scanf("%lld", &id);

    while (getchar() != '\n');

    EnterCriticalSection(&lock);

    Task *t = findTask(id);

    if (!t) {
        printf("Task not found.\n");

        LeaveCriticalSection(&lock);
        return;
    }

    printf("Enter new title: ");
    fgets(title, sizeof(title), stdin);
    title[strcspn(title, "\r\n")] = 0;

    printf("Enter new priority (1-5): ");

    if (scanf("%d", &priority) != 1) {
        while (getchar() != '\n');

        LeaveCriticalSection(&lock);
        return;
    }

    while (getchar() != '\n');

    if (!title[0] || priority < 1 || priority > 5) {
        printf("Invalid input.\n");

        LeaveCriticalSection(&lock);
        return;
    }

    escape(title, safe);

    char *p = strstr(t->json, "\"title\"");

    if (p) {
        p = strchr(p, ':') + 1;

        while (*p && isspace(*p))
            p++;

        char *end = strchr(p + 1, '"');

        if (end) {
            char temp[SIZE];

            *end = '\0';

            snprintf(temp, sizeof(temp), "%.*s\"%s\"%s",
                (int)(p - t->json),
                t->json, safe, end + 1);

            strcpy(t->json, temp);
        }
    }

    char number[30];
    sprintf(number, "%d", priority);

    p = strstr(t->json, "\"priority\"");

    if (p) {
        p = strchr(p, ':') + 1;

        while (*p && isspace(*p))
            p++;

        char *end = p;

        while (isdigit(*end))
            end++;

        char temp[SIZE];

        snprintf(temp, sizeof(temp), "%.*s%s%s",
            (int)(p - t->json),
            t->json, number, end);

        strcpy(t->json, temp);
    }

    strcpy(t->title, title);

    saveTasks();

    printf("Task updated.\n");

    LeaveCriticalSection(&lock);
}

/* Delete task using ID */
void deleteTask() {
    long long id;

    printf("Enter task ID: ");
    scanf("%lld", &id);

    while (getchar() != '\n');

    EnterCriticalSection(&lock);

    Task *p = head;
    Task *previous = NULL;

    while (p) {
        if (p->id == id) {

            if (previous)
                previous->next = p->next;
            else
                head = p->next;

            free(p);

            saveTasks();

            printf("Task deleted.\n");

            LeaveCriticalSection(&lock);
            return;
        }

        previous = p;
        p = p->next;
    }

    printf("Task not found.\n");

    LeaveCriticalSection(&lock);
}

/* Menu-driven task management */
void menu() {
    int choice;

    while (1) {

        printf("\n====== REMINDME ======\n");

        printf("1. Add Task\n");
        printf("2. Display All Tasks\n");
        printf("3. Search Task\n");
        printf("4. Update Task\n");
        printf("5. Delete Task\n");
        printf("6. Exit\n");

        printf("Enter choice: ");

        if (scanf("%d", &choice) != 1) {
            while (getchar() != '\n');
            continue;
        }

        while (getchar() != '\n');

        switch (choice) {

            case 1:
                addTask();
                break;

            case 2:
                displayTasks();
                break;

            case 3:
                searchTask();
                break;

            case 4:
                updateTask();
                break;

            case 5:
                deleteTask();
                break;

            case 6:
                return;

            default:
                printf("Invalid choice.\n");
        }
    }
}

/* Send HTTP response to browser */
void sendResponse(SOCKET client, char *type, char *body) {
    char header[512];

    sprintf(header,
        "HTTP/1.1 200 OK\r\nContent-Type: %s\r\n"
        "Content-Length: %d\r\n"
        "Access-Control-Allow-Origin: *\r\n"
        "Access-Control-Allow-Headers: Content-Type\r\n"
        "Access-Control-Allow-Methods: GET, POST, OPTIONS\r\n"
        "Connection: close\r\n\r\n",
        type, (int)strlen(body));

    send(client, header, strlen(header), 0);
    send(client, body, strlen(body), 0);
}

/* Send HTML and CSS files to browser */
void sendFile(SOCKET client, char *name, char *type) {
    FILE *fp = fopen(name, "rb");

    if (!fp) {
        sendResponse(client, "text/plain", "File not found");
        return;
    }

    char data[4096];
    char header[256];

    fseek(fp, 0, SEEK_END);
    long size = ftell(fp);
    rewind(fp);

    sprintf(header,
        "HTTP/1.1 200 OK\r\nContent-Type: %s\r\n"
        "Content-Length: %ld\r\n"
        "Connection: close\r\n\r\n",
        type, size);

    send(client, header, strlen(header), 0);

    int n;

    while ((n = fread(data, 1, sizeof(data), fp)) > 0)
        send(client, data, n, 0);

    fclose(fp);
}

/* Send all tasks to website */
void sendTasks(SOCKET client) {
    char *body = calloc(1, 2000000);

    if (!body) return;

    strcat(body, "[");

    EnterCriticalSection(&lock);

    Task *p = head;
    int first = 1;

    while (p) {
        if (!first)
            strcat(body, ",");

        strcat(body, p->json);

        first = 0;
        p = p->next;
    }

    LeaveCriticalSection(&lock);

    strcat(body, "]");

    sendResponse(client, "application/json", body);

    free(body);
}

/* C-based HTTP web server */
DWORD WINAPI server(void *arg) {
    SOCKET s, client;

    struct sockaddr_in addr;

    char *request = malloc(2000000);

    s = socket(AF_INET, SOCK_STREAM, 0);

    if (s == INVALID_SOCKET)
        return 1;

    int opt = 1;

    setsockopt(s, SOL_SOCKET, SO_REUSEADDR,
               (char *)&opt, sizeof(opt));

    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port = htons(PORT);

    if (bind(s, (struct sockaddr *)&addr,
             sizeof(addr)) == SOCKET_ERROR) {

        printf("Port 8080 is already in use.\n");

        closesocket(s);
        free(request);

        return 1;
    }

    listen(s, 10);

    printf("\nWebsite: http://localhost:8080\n");

    while (1) {

        client = accept(s, NULL, NULL);

        if (client == INVALID_SOCKET)
            continue;

        int total = 0;
        int n;

        while (total < 1999999 &&
              (n = recv(client, request + total,
                        1999999 - total, 0)) > 0) {

            total += n;
            request[total] = '\0';

            char *end = strstr(request, "\r\n\r\n");

            if (end) {

                int headerSize = (int)(end + 4 - request);

                char *cl = strstr(request, "Content-Length:");

                int length = cl ? atoi(cl + 15) : 0;

                if (total >= headerSize + length)
                    break;
            }
            else if (total > 10000) {
                break;
            }
        }

        request[total] = '\0';

        if (!strncmp(request, "GET /api/tasks", 14)) {

            sendTasks(client);

        }
        else if (!strncmp(request, "POST /api/tasks", 15)) {

            char *body = strstr(request, "\r\n\r\n");

            if (body) {

                EnterCriticalSection(&lock);

                int ok = importTasks(body + 4);

                LeaveCriticalSection(&lock);

                sendResponse(client, "application/json",
                    ok ? "{\"success\":true}"
                       : "{\"success\":false}");
            }
            else {
                sendResponse(client, "application/json",
                             "{\"success\":false}");
            }

        }
        else if (!strncmp(request, "OPTIONS ", 8)) {

            sendResponse(client, "text/plain", "");

        }
        else if (!strncmp(request, "GET /style.css", 14)) {

            sendFile(client, "style.css", "text/css");

        }
        else if (!strncmp(request, "GET /", 5)) {

            sendFile(client, "index.html", "text/html");

        }
        else {

            sendResponse(client, "text/plain", "Not found");
        }

        closesocket(client);
    }

    closesocket(s);
    free(request);

    return 0;
}

/* Main function */
int main() {
    WSADATA wsa;

    WSAStartup(MAKEWORD(2, 2), &wsa);

    InitializeCriticalSection(&lock);

    CreateDirectoryA("data", NULL);

    loadTasks();

    HANDLE thread = CreateThread(
        NULL, 0, server, NULL, 0, NULL
    );

    printf("REMINDME TASK MANAGEMENT SYSTEM\n");

    printf("Loaded tasks: %d\n", countTasks());

    menu();

    printf("Keep the program running to use the website.\n");

    WaitForSingleObject(thread, INFINITE);

    CloseHandle(thread);

    DeleteCriticalSection(&lock);

    WSACleanup();

    return 0;
}
