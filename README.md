# Employee-Salary-Management-System-Using-File-Handling
### The C++ Code (For your main.cpp)
```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <iomanip>

using namespace std;

class Employee {
private:
    int id; string name; double salary;
public:
    Employee(int i, string n, double s) : id(i), name(n), salary(s) {}

    void calculateSalary() { salary = (salary * 1.10) - 50.0; }

    void display() const {
        cout << "ID: " << id << " | Name: " << name << " | Updated: $" << fixed << setprecision(2) << salary << endl;
    }

    string getData() const { return to_string(id) + " " + name + " " + to_string(salary); }
};

int main() {
    vector<Employee> list;
    ifstream fin("employees.txt");
    
    if (!fin) { cerr << "Error: File not found!"; return 1; }

    int id; string name; double sal;
    while (fin >> id >> name >> sal) list.push_back(Employee(id, name, sal));
    fin.close();

    ofstream fout("employees_updated.txt");
    for (auto& e : list) {
        e.calculateSalary();
        e.display();
        fout << e.getData() << endl;
    }
    fout.close();

    return 0;
}
