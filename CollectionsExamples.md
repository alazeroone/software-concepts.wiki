package org.nura.prep;

import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.stream.Collectors;

// No package declaration for simplicity in 'prep' directory

public class EmployeeStreamProblems {

    public static class Employee {
        private String name;
        private int id;
        private String department;
        private double salary;
        private String designation;

        public Employee(String name, int id, String department, double salary, String designation) {
            this.name = name;
            this.id = id;
            this.department = department;
            this.salary = salary;
            this.designation = designation;
        }

        // Getters for all fields
        public String getName() { return name; }
        public int getId() { return id; }
        public String getDepartment() { return department; }
        public double getSalary() { return salary; }
        public String getDesignation() { return designation; }

        @Override
        public String toString() {
            return "Employee{" +
                    "name='" + name + '\'' +
                    ", id=" + id +
                    ", department='" + department + '\'' +
                    ", salary=" + salary +
                    ", designation='" + designation + '\'' +
                    '}';
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Employee employee = (Employee) o;
            return id == employee.id &&
                    Double.compare(employee.salary, salary) == 0 &&
                    name.equals(employee.name) &&
                    department.equals(employee.department) &&
                    designation.equals(employee.designation);
        }

        @Override
        public int hashCode() {
            int result = name.hashCode();
            result = 31 * result + id;
            result = 31 * result + department.hashCode();
            result = 31 * result + Double.hashCode(salary);
            result = 31 * result + designation.hashCode();
            return result;
        }
    }

    public static List<Employee> getEmployees() {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("John", 1, "HR", 50000, "Manager"));
        employees.add(new Employee("Jane", 2, "HR", 60000, "Senior Manager"));
        employees.add(new Employee("Jack", 3, "IT", 70000, "Developer"));
        employees.add(new Employee("Jill", 4, "IT", 80000, "Senior Developer"));
        employees.add(new Employee("Joe", 5, "Finance", 90000, "Analyst"));
        employees.add(new Employee("Judy", 6, "Finance", 100000, "Senior Analyst"));
        employees.add(new Employee("Jim", 7, "HR", 55000, "Manager"));
        employees.add(new Employee("Jake", 8, "HR", 65000, "Senior Manager"));
        employees.add(new Employee("Jasmine", 9, "IT", 75000, "Developer"));
        employees.add(new Employee("Jordan", 10, "IT", 85000, "Senior Developer"));
        employees.add(new Employee("Jared", 11, "Finance", 95000, "Analyst"));
        employees.add(new Employee("Jenna", 12, "Finance", 105000, "Senior Analyst"));
        employees.add(new Employee("Jasper", 13, "HR", 58000, "Manager"));
        return employees;
    }

    // --- Problem 1: Get all employee names ---
    // Expected output: List<String>
    public static List<String> getAllEmployeeNames(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .map(Employee::getName)
                .collect(Collectors.toList());
    }

    // --- Problem 2: Get all employees in the "IT" department ---
    // Expected output: List<Employee>
    public static List<Employee> getITDepartmentEmployees(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getDepartment().equals("IT"))
                .collect(Collectors.toList());
    }

    // --- Problem 3: Get employees with salary greater than 70000 ---
    // Expected output: List<Employee>
    public static List<Employee> getHighSalaryEmployees(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getSalary() > 70000)
                .peek(System.out::println)
                .collect(Collectors.toList());
    }

    // --- Problem 4: Calculate the average salary of all employees ---
    // Expected output: double
    public static double getAverageSalary(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .mapToDouble(Employee::getSalary)
                .average()
                .orElse(0.0);
    }

    // --- Problem 5: Group employees by department ---
    // Expected output: Map<String, List<Employee>>
    public static Map<String, List<Employee>> groupEmployeesByDepartment(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment));
    }

    // --- Problem 6: Find the employee with the highest salary ---
    // Expected output: Optional<Employee>
    public static Optional<Employee> getEmployeeWithHighestSalary(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .max(Comparator.comparing(Employee::getSalary));
    }

    // --- Problem 7: Sort employees by name in ascending order ---
    // Expected output: List<Employee>
    public static List<Employee> sortEmployeesByName(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .sorted(Comparator.comparing(Employee::getName))
                .collect(Collectors.toList());
    }

    // --- Problem 8: Count the number of employees in each department ---
    // Expected output: Map<String, Long>
    public static Map<String, Long> countEmployeesPerDepartment(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment,Collectors.counting()));
    }

    // --- Problem 9: Get a distinct list of all departments ---
    // Expected output: Set<String>
    public static Set<String> getAllDepartments(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .map(Employee::getDepartment)
                .collect(Collectors.toSet());
    }

    // --- Problem 10: Get all employees with "Manager" in their designation ---
    // Expected output: List<Employee>
    public static List<Employee> getManagers(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getDesignation().contains("Manager"))
                .collect(Collectors.toList());
    }

    // --- Problem 11: Calculate the total salary of all employees ---
    // Expected output: double
    public static double getTotalSalary(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .mapToDouble(Employee::getSalary)
                .sum();
    }

    // --- Problem 12: Get names of employees in "IT" department, sorted by salary in descending order ---
    // Expected output: List<String>
    public static List<String> getITEmployeeNamesSortedBySalaryDesc(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getDepartment().equals("IT"))
                .sorted(Comparator.comparing(Employee::getSalary).reversed())
                .map(Employee::getName)
                .collect(Collectors.toList());
    }

    // --- Problem 13: Calculate the average salary per department ---
    // Expected output: Map<String, Double>
    public static Map<String, Double> getAverageSalaryPerDepartment(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.averagingDouble(Employee::getSalary)));
    }

    // --- Problem 14: Get employees with salary between 70000 and 90000 (inclusive) ---
    // Expected output: List<Employee>
    public static List<Employee> getEmployeesInSalaryRange(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getSalary()>= 70000 && employee.getSalary() <= 90000)
                .collect(Collectors.toList());
    }

    // --- Problem 15: Create a Map where Employee ID is the key and Employee Name is the value ---
    // Expected output: Map<Integer, String>
    public static Map<Integer, String> mapEmployeeIdToName(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .collect(Collectors.toMap(Employee::getId, Employee::getName));
    }

    // --- Problem 16: Check if any employee has a salary greater than 100000 ---
    // Expected output: boolean
    public static boolean checkHighEarnerExists(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .anyMatch(employee -> employee.getSalary() > 100000);
    }

    // --- Problem 17: Find the employee with the minimum salary in the "IT" department ---
    // Expected output: Optional<Employee>
    public static Optional<Employee> getMinSalaryITEmployee(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .filter(employee -> employee.getDepartment().equals("IT"))
                .min(Comparator.comparing(Employee::getSalary));
    }

    // --- Problem 18: Partition employees into two groups: high salary (> 75000) and low salary ---
    // Expected output: Map<Boolean, List<Employee>>
    public static Map<Boolean, List<Employee>> partitionEmployeesBySalary(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .collect(Collectors.partitioningBy(employee -> employee.getSalary() > 75000));
    }

    // --- Problem 19: Concatenate all employee names into a single string, separated by a comma ---
    // Expected output: String
    public static String concatenateEmployeeNames(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .map(Employee::getName)
                .collect(Collectors.joining(", "));
    }

    // --- Problem 20: Get the names of the top 3 highest paid employees ---
    // Expected output: List<String>
    public static List<String> getTop3HighestPaidEmployeeNames(List<Employee> employees) {
        // Your code here. Replace the return statement with your solution.
        return employees.stream()
                .sorted(Comparator.comparing(Employee::getSalary).reversed())
                .limit(3)
                .map(Employee::getName)
                .collect(Collectors.toList());
    }
}
