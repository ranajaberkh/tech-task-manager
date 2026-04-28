# tech-task-manager
#include <iostream>
#include <string>
#include <vector>

using namespace std;

struct Task {
    int id;
    string title;
    string priority;
};

int main() {
    vector<Task> taskList;
    int choice;

    while (true) {
        cout << "\n--- Tech Task Manager ---\n";
        cout << "1. Add Task\n2. Show Tasks\n3. Exit\nChoose: ";
        cin >> choice;

        if (choice == 1) {
            Task t;
            cout << "Task ID: "; cin >> t.id;
            cout << "Task Title: "; cin.ignore(); getline(cin, t.title);
            cout << "Priority (High/Low): "; getline(cin, t.priority);
            taskList.push_back(t);
            cout << "Task added!\n";
        } 
        else if (choice == 2) {
            cout << "\n--- Your Tasks ---\n";
            for (const auto& t : taskList) {
                cout << "ID: " << t.id << " | Title: " << t.title << " | Priority: " << t.priority << endl;
            }
        } 
        else if (choice == 3) break;
    }
    return 0;
}
