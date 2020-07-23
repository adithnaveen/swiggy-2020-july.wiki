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



	
error 
custom err 

GO - defer 
   Reading A File 
   Writing content to  A File 
   DB Connection 
   
java.lang; 

class MyException extends Exception {}

1000 / sec 
func doSomeDBWork() {
	try {
		open() 
		// do job  - 5ms (2ms broke )
	}catch(Exception e) {} 
	finally {
		close()
	}
}








func doSomeDBWork() {
	defer close() // 100% (LIFO)
	open() 

}









main


 <-  top 



prints 
Connection Open 
not defer in myFuct 
i'm defer in myFunc
do Work 
Statement 2
Statement 1 
connection Close 







prints 
Connection Open 
not defer in myFuct 
i'm defer in myFunc
do Work 
Statement 2
Statement 1 
connection Close 



1. Problem statement - Business Values 
2. Follow rules write the code - Technical Values 
	GitHub - 
	Flat file 
	Model / Algorithm used for production 
	Extract of Data 
	Expected Output 
	Presentation of Output 
	Data -> Information (Parameters for Prediction)
--
	Testing 
	Bench marking 
	Cucurrency 
	Http Req, Http Res 
	RestAPI 
	
3. Timeline 
     SLA 

   how can you divide the work 


.csv  
OrderId Cost No Of Items CusotmerName Address  [items]  		lineitem 
  101   300.    3.           Naveen      blr.     dosa.    		 1 
  101   300.    3.           Naveen      blr.     Roti curry     2 
  101   300.    3.           Naveen      blr.     Sweet  		 3 	
  


json 
order {
	orderId:101, 
	cost:300, 
	noofitems:3, 
	customerName:"naveen", 
	address:blr, 
	items: [
		dosa, roti curry, sweet 
	]
}


 