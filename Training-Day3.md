Interfaces 
1. Contract 

// stack 
type Employee interface{
   Salary() int
}

// heap 
type ProjectManager struct  {
// to make it public - Role 
// this will be local - role 
     role string 
} - India 
type TeamLeader struct {} - Germany 
type SoftwareEngineer struct {} - france  

func (pm ProjectManager ) Salary () int {
}

func (tl TeamLeader) Salary () int {
}

func (se SoftwareEngineer ) Salary () int {
}

main  () {
    emp1:= Employee (ProjectManager {} ) 
    emp1.drawSalary() 

    emp2:=TeamLeader{} 
    emp2.salary () 

    emp3:= SoftwareEngineer  {} 
    emp3.sal() 


    emps := [] Employee (ProjectManager{}, TeamLeader{}, SoftwareEngineer{})

    for emp: range emps {
        fmt.println(emp.Salary()); 
    }

}






i. they are employee 
ii. work 
iii. draw salary 





contract 
Java 
200    
`public interface Shape {`
    `public void area(); `
`}`
  `class Rect implements Shape {`
     `public void area() {}`
  `}`
  `class Circle   implements Shape {`
     `public void area() {} `
  `}`

`class BusinessLogic{`
   `public static void showArea(Shape s) {`
    `s.area() `
   `}`
`}`
`public class Impl {`
   `public static void main(String args []) {`
       `Shape [] shapes = new Shapes[5]; `
       `shapes[0] = new Rect(); `
       `shapes[1] = new Circle(); `
       `shapes[2] = new Rect(); `
       `shapes[3] = new Circle(); `
       `shapes[4] = new Rect(); `

       `for (Shape temp : shapes) {`
             `BusinessLogic.showArea(temp) `
       `}`

   `}`
`}`







`C++ `

`// everyclass which extends Shape should override the method `
`class Shape {`
   `public : `
       `public void area()==0; `
`}`


Go 



class Hello {
	Hello() {}
	Hello(String name) {}
}

the struct will never contain methods 
where class will have 



ifx:= 3; x<10  {
	// true 
} else {
	// false 
}

func DoSomething() {} 
func AddValues(v1 int, v2 int) int {}
func AddValues(v1 , v2 int) int {}
func AddValues (values ... int) int {}
func AddValues (name string, values ... int) int {}
func AddValues (values ... int, name string) int {} (invalid )


func AddValues (name string, values ... int) (int, string)  {}

func AddValues (name string, values ... int) (num int, name string)  {
	do not return the value 
}

libraries, module approach 






library - folder 
    impl - folder 
	// import stringutil 
	
		main() {
			FullName()
		}
		
	stringutil - folder (package)
	// import should be here 
		FullName() -> strings.ToUpper()
		FullNameNakedReturn()

./library/impl> export GOPATH="<root folder where you are working>"
./library/impl> go install 	



	

	
	
	mathutil 
		// import math 
	osutil 
		// import os 




 






