# TypescriptNotes

What is TypeScript?

TypeScript is a strongly typed programming language developed by Microsoft. It is a superset of JavaScript, which means it supports all JavaScript features along with additional features like static typing, interfaces, generics, and access modifiers.

TypeScript code is converted into JavaScript before running in the browser or Node.js.

Why do we use TypeScript?
- To identify errors during development.
- To define data types for variables and functions.
- To make code more readable and maintainable.
- To improve code quality in large applications.
- To get better IDE support and auto-completion.
- To make applications easier to manage when multiple developers work together.

- TypeScript is a strongly typed programming language developed by Microsoft. It is a superset of JavaScript, which means it supports all JavaScript features along with additional features like static typing, interfaces, generics, and access modifiers.
We use TypeScript because JavaScript does not enforce data types. So, sometimes we may accidentally assign an incorrect value to a variable.
TypeScript helps us identify these errors during development itself.
It also provides features like interfaces, generics, classes, and access modifiers.
One important thing is that TypeScript code is converted into JavaScript before execution.
So, TypeScript helps us write more reliable, maintainable, and scalable applications.

- Example
// JavaScript example
let username = "Abitha";
username = 100; // JavaScript allows this.

// TypeScript example
let userName: string = "Abitha";

// userName = 100;
// Error: Type 'number' is not assignable to type 'string'.

Class: In typescript class is a blueprint for creating objects.it allows us to define properties and methods in one place and we can create a multiple objects using a single class.
Object: An object is a instance of class. we can create an object using the new keyword and we can access the properties and methods of the class.
Constructor: it automatically execute when you create a new instance of class using the new keyword. purpose is to initialize object properties and setup its initial value.


Example:
class Employee {
    name: string = "Abitha";
    role: string = "Frontend Developer";

    display(): void {
        console.log(this.name);
        console.log(this.role);
    }
}

const employee1 = new Employee();
employee1.display();

Employee is the class, and employee1 is the object. Through this object, we can access the properties and methods of the class.

Tuple: A tuple is a typescript datatype that allows us to store multiple values with different data types in a fixed order.
unlike a normal array and we can define the data type of each element.

Tuples only have strongly defined types for the initial values:

Example:
let employee : [number,string,number];
employee = [1,'paari',23];
console.log('employee',employee);

**Tuple Destructuring:**
const values :[number,number,number,number,number,string]= [1,2,3,4,5,'abc'];
const [x,y] = values;
values.push('arun');
employee.push('welcome!')
console.log('x',x,'y',y,'employee',employee,'values',values)

**Readonly**
const colors :readonly [string,string] = ['blue','red'];
// colors.push('pink')
console.log('colors',colors);

**Difference between array and tuple**
- both are storing multiple values with different data types but the main difference is how they handle data.
- array we can store multiple values with different data types but in tuple we need to define the type and the position of each element.

**Optional Property(?):**
An optional property is a property that may or may not be provided when creating an object. In TypeScript, we use a question mark before the colon to define it. For example, in an Employee interface, name and age are mandatory, but email is optional. So, we can create an employee object with or without an email.

**Example:**
interface empDetails {
  id:number;
  name:string;
  age:number;
  email?:string;
}
const details:empDetails = {
    id:1,
    name:'abc',
    age:20,
}

console.log('details',details)

An optional property is a property that may or may not be provided when creating an object. In TypeScript, we use a question mark before the colon to define it. For example, in an Employee interface, name and age are mandatory, but email is optional. So, we can create an employee object with or without an email.

**Interface:**
An interface is a structure that defines the properties and methods of an object should have.

**Example**

interface Employee {
    id: number;
    name: string;
    role: string;

    displayDetails(): void;
}

const employee: Employee = {
    id: 101,
    name: "Abitha",
    role: "Frontend Developer",

    displayDetails() {
        console.log(this.name);
        console.log(this.role);
    }
};

employee.displayDetails();

**Function**
Function is a reusable block of code designed to perform a specific task. In typescript we can explicitly declared the exact data types for both parameter and output.

function CalculateSum(a:number,b:number):number{
return a+b;
}
const result = CalculateSum(5,1);
console.log('result',result);

Ex:
In TypeScript, a function is a reusable block of code that performs a specific task.
One advantage of TypeScript is that we can define types for function parameters and return values.
For example, I created an addNumbers function that accepts two number parameters and returns a number.
If I pass a string instead of a number, TypeScript identifies the error

**anonymous function:**
it is a function without giving a name and assign it to a variable is called the anonymous function.

Ex:
const greetUser = function(name:string):string{
return name;
}
console.log('greetUser',greetUser('abcabc'));

**Interface:**
An interface is used to define the structure or shape of an object. It specifies which properties and methods an object should contain/accept.
interface is primarily used to define the object structures.

interface Student {
    name: string;
    age: number;
    course: string;
}

const student: Student = {
    name: "David",
    age: 22,
    course: "JavaScript"
};

For example, imagine we are developing an student management application.
Every student should have a name, age, and course.
So, we can create an interface called Student and define these three properties inside it.
Whenever we create a student object using this interface, the object must follow the structure defined in the interface.
If we miss a required property or provide an incorrect data type, TypeScript will show an error.
One important feature of an interface is that we can extend one interface using another interface.
So, interface is mainly useful for defining object structures and supporting inheritance through the extends keyword.

**Type / Type alias:**
In TypeScript, the type keyword is used to create a custom type. It allows us to define the structure of data, including properties and their data types.
But type is more flexible because it can define objects, unions, intersections, tuples, and function types. 

**Example:**

type Employee = {
    name: string;
    age: number;
    salary: number;
};

const employee: Employee = {
    name: "John",
    age: 25,
    salary: 30000
};

For example, imagine we are developing an employee management application. Every employee has a name, age, and salary.
Instead of defining these properties repeatedly, we can create a custom type called Employee.
Inside that type, we define the name as a string, age as a number, and salary as a number.
Whenever we create an employee object, we can use the Employee type. TypeScript automatically checks whether the object follows the defined structure.
So, basically, type helps us define and reuse the structure of data.

**Union Type:**
A union type allows a variable to store more than one specified data type. We use the pipe (|) symbol to define a union.

Example:
let userId: string | number;
userId = 101;
userId = "USER101";

Union type means combining two or more data types into a single variable.

For example, imagine we have a user ID in our application.
Sometimes the user ID may be a number, like 101, and sometimes it may be a string, like USER101.
In this situation, instead of creating two separate variables, we can use a union type.
We use the pipe symbol to combine string and number.
So, the same variable can accept either a string or a number.
But it will not accept any other data type, like boolean.
Basically, union means OR. It allows a variable to accept one type or another type.

**Intersection:**
An intersection type combines two or more types into a single type. We use the ampersand (&) symbol to combine them.
The resulting type must contain all the properties from the combined types.

Example:
type person={
    name: string;
    age:number;
}
type employee={
    salary:number;
    department:string;
}

type empDetails = person & employee;
const Emp : empDetails ={
    name:'abc',
    age:20,
    salary:10000,
    department:'cse'
}
console.log('Emp',Emp);

For example, imagine we have two types in an employee management application.
The first type is Person, which contains name and age.
The second type is Employee, which contains salary and department.
Now, imagine we need an object that should contain all four properties.
Instead of writing all the properties again, we can combine both types using the ampersand symbol.
This is called an intersection type.
Now, the EmployeeDetails type contains the properties from both Person and Employee.
Whenever we create an object using EmployeeDetails, we must provide all four properties.
So, basically, intersection means AND. It combines multiple types, and the resulting object must satisfy all of them.

