#include <iostream>
#include <vector>
#include <string>

using namespace std;

class Student {
public:
    int rollNo;
    string name;
    float marks;

    void input() {
        cout << "Enter Roll Number: ";
        cin >> rollNo;

        cin.ignore();
        cout << "Enter Name: ";
        getline(cin, name);

        cout << "Enter Marks: ";
        cin >> marks;
    }

    void display() {
        cout << "\nRoll Number: " << rollNo;
        cout << "\nName: " << name;
        cout << "\nMarks: " << marks << endl;
    }
};

int main() {
    vector<Student> students;
    int choice;

    do {
        cout << "\n===== Student Management System =====";
        cout << "\n1. Add Student";
        cout << "\n2. Display All Students";
        cout << "\n3. Search Student";
        cout << "\n4. Exit";
        cout << "\nEnter your choice: ";
        cin >> choice;

        switch (choice) {
        case 1: {
            Student s;
            s.input();
            students.push_back(s);
            cout << "Student Added Successfully!\n";
            break;
        }

        case 2: {
            if (students.empty()) {
                cout << "No student records found.\n";
            } else {
                cout << "\n--- Student Records ---\n";
                for (auto &s : students) {
                    s.display();
                }
            }
            break;
        }

        case 3: {
            int roll;
            bool found = false;

            cout << "Enter Roll Number to Search: ";
            cin >> roll;

            for (auto &s : students) {
                if (s.rollNo == roll) {
                    cout << "\nStudent Found:\n";
                    s.display();
                    found = true;
                    break;
                }
            }

            if (!found) {
                cout << "Student not found.\n";
            }
            break;
        }

        case 4:
            cout << "Exiting Program...\n";
            break;

        default:
            cout << "Invalid Choice!\n";
        }

    } while (choice != 4);

    return 0;
}
