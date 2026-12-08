### Sun microsystem
- Open JDK is the main one

JDK - tools & library

JRE - gives env to run java program

JVM - place where actual java program runs

![Image description](/public/1.png)

- Everything in Java should be inside the class

![Image description](/public/2.png)

![Image description](/public/3.png)


### quick learn
```java

class Test{
    public static void main(String[] args){
        System.out.println("Hello World!");
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}

/*
ekanshgupta@Ekanshs-Air Java % java Test one two
Hello World!
one
two
*/
```

## Data Types
- Check operand data types to avoid potential data loss during type conversion, while performing operations.
```java
class Test{
    public static void main(String[] args){
        // Whole Numbers
            // byte     - 1
            // short    - 2
            // int      - 4
            // long     - 8

        byte a = 128;
        /*
        Test.java:9: error: incompatible types: possible lossy conversion from int to byte
            byte a = 128;
                 ^
        1 error
        */

        // -2^(n-1) -> +2^(n-1) - 1

        System.out.println(Byte.MIN_VALUE);     // -128
        System.out.println(Byte.MAX_VALUE);     // 127

        long a1 = 53453342342342;
        /*
        Test.java:22: error: integer number too large
            long a1 = 53453342342342;
                  ^
        1 error
        */
        long a1 = 53453342342342l; // 'l' is required if value is outside int range becz bydefault it consider as int

        // Decimal
            // float - 7 digit of precision
            // double
        
        float a = 323.43434423f;     // required 'f' to represent in float
        double b = 332.3423432;
        System.out.println(a);
        System.out.println(b);

        System.out.println(Float.MIN_VALUE);
        System.out.println(Float.MAX_VALUE);
        /*
        323.43436
        332.3423432
        1.4E-45
        3.4028235E38
        */

       // Character
            // char

        char c = 'a';
        System.out.println(c);
        System.out.println((int) c);
        System.out.println((int) Character.MIN_VALUE);
        System.out.println((int) Character.MAX_VALUE);
        /*
        a
        97
        0
        65535
        */

       // boolean
        boolean d = true;
        System.out.println(d);   // true

        long a = Long.MAX_VALUE;    // 01111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111
        System.out.println(a);      // 9223372036854775807
        int b = (int) a;    // 11111111 11111111 11111111 11111111
        System.out.println(b);      // -1 becz of 2's complement

        System.out.println(Integer.toBinaryString(5));  // 101

        int a = 438347634;
        int b = a * 24223;
        System.out.println(b);  // 935582670
        // expected actual response is 10618094738382

        long d = a * 24223;
        System.out.println(d);  // 935582670

        long e = 438347634;
        long f = e * 24223;
        System.out.println(f);  // 10618094738382
       
        byte g = 5;
        g = g + 10;
        System.out.println(g);
        
        /*
        Test.java:4: error: incompatible types: possible lossy conversion from int to byte
            g = g + 10;
                ^
        1 error
        */

    }
}
```

## Operators
- New thing is Unsigned right shift operator
```java
class Test{
    public static void main(String[] args){
        /*
        and operator &
        or operator |
        xor ^
        not ~
        left shift <<
        right shift >>
        unsigned right shift >>>
        */

       int a = 5;
       int b = ~a;
       System.out.println(b);   // -6 becz 2's complliment
       System.out.println(Integer.toBinaryString(b));   // 11111111111111111111111111111010
       System.out.println(b>>2);    // -2
       System.out.println(b>>>2);   // 1073741822
    }
}
```

## print statement
```java
class Test{
    public static void main(String[] args){
    //    System.out.println(System.getenv());
       System.out.println("Sum" + 1 + 2);   // Sum12
       System.out.printf("%s of %d & %d = %d\n", "Sum", 1, 2, (1+2));   // Sum of 1 & 2 = 3
       System.out.printf("%s of %d & %.3f = %.2f\n", "Sum", 1, 2.3f, 1+2.3f);   // Sum of 1 & 2.300 = 3.30
    }
}
```

## String
- Immutable
```java
class Test{
    public static void main(String[] args){
        String name = "Ekansh Gupta";
        System.out.println(name);   // Ekansh Gupta
        String str1 = new String("Ekansh Gupta");
        System.out.println(str1);    // Ekansh Gupta
        String str2 = new String("Ekansh Gupta");
        System.out.println(str2);    // Ekansh Gupta

        System.out.println(str1 == str2);   // false

        String name2 = "Ekansh Gupta";

        System.out.println(name == name2);  // true

        Student std1 = new Student();
        std1.name = "Ekansh";
        std1.rollno = 1;
        std1.address = "Bewar";

        System.out.println(std1.name);  // Ekansh
    }
}
```

### String Methods
```java
class Test{
    public static void main(String[] args){
        String str1 = "Ekansh Gupta";
        System.out.println(str1.length());  // 12
        System.out.println(str1.charAt(2)); // a
        System.out.println(str1.charAt(str1.length()-1));   // a
        String str2 = "Ekansh gupta";
        System.out.println(str1.equals(str2));  // false
        System.out.println(str1.equalsIgnoreCase(str2));    // true
        System.out.println(str1.compareTo(str2));   // -32
        String str3 = "  Ekansh   ";
        System.out.println(str3.trim());    // Ekansh
        System.out.println(str1.substring(2, 5));   // ans
        System.out.println(str1.toUpperCase()); // EKANSH GUPTA
        System.out.println(str1.toLowerCase()); // ekansh gupta
        System.out.println(str1.replace("up", "xx"));   // Ekansh Gxxta
        System.out.println(str1.contains("gup"));   // false
        System.out.println(str1.startsWith("Gu"));  // false
        System.out.println(str1.endsWith("ta"));    // true
        String str4 = "   ";
        System.out.println(str4.isEmpty());   // false
        System.out.println(str4.isBlank());   // true
        System.out.println(str1.indexOf("a"));  // 2
        System.out.println(str1.lastIndexOf("a"));  // 11
        System.out.println(str1.indexOf("a", 5));   // 11

        // Specail Methods
        int a1 = 45;
        String str5 = String.valueOf(a1);
        System.out.println(str5);   // 45
        String str6 = String.format("Hii %s %d", "Everyone", 100);
        System.out.println(str6);   // Hii Everyone 100
    }
}

```

## Logical operators
```java 
class Test{
    public static void main(String[] args){
        // Relational Operators
            // < > == != 
        
        // Logical Operators
            // and &&, or ||, not !

        // Conditional

        if(1<2){
            System.out.println("if block executed");
        }
        else if(1>0){
            System.out.println("else if block executed");
        }
        else{
            System.out.println("else block executed");
        }



        // Switch Case 
        // - always use the break statement to break the flow if middle becomes true
        // - Without {} backets only allow one line statement 
        int day = 7;
        switch(day){
            case 1:{
                System.out.println("Monday");
                break;
            }
            case 2:{
                System.out.println("Tuesday");
                break;
            }
            case 3:{
                System.out.println("Wednesday");
                break;
            }
            case 4:{
                System.out.println("Thursday");
                break;
            }
            case 5:{
                System.out.println("Friday");
                break;
            }
            case 6:{
                System.out.println("Saturday");
                break;
            }
            case 7:{
                System.out.println("Sunday");
                break;
            }
            default:{
                System.out.println("Incorrect day");
            }
        }
    }
}
```

## Loops

```java
class Test{
    public static void main(String[] args){
        // While loop
        int i = 0;
        while(i<10){
            System.out.println(i);
            i++;
        }

        // do while
        do{
            System.out.println(i);
            i++;
        }while(i<10);

        // for loop
        for(int j = 0; j<10; j++){
            System.out.println(j);
        }

        // Problem-1
        /*
            1
            10
            100
            1000
            10000
            100000
        */
        for(int i=1;i<=100000;i*=10){
            System.out.println(i);
        }

        /*
            *
            **
            ***
            ****
            *****
        */
        for(int i=0;i<5;i++){
            for(int j=0;j<=i;j++){
                System.out.print('*');
            }
            System.out.println();
        }

        for(int i=0;i<10;i++){
            if(i==5) break;
            System.out.println(i);
        }

        /*
            0
            1
            2
            3
            4
        */

       for(int i=0;i<10;i++){
            if(i==5) continue;
            System.out.println(i);
        }

        /*
            0
            1
            2
            3
            4
            6
            7
            8
            9
        */

    }
}
```

## Arrays
```java
class Test{
    public static void main(String[] args){
        // - bydeafult assigned with zero value
        int[] arr = new int[10];
        arr[3] = 45;
        for(int i=0;i<arr.length;i++){
            System.out.println(arr[i]);
        }
        /*
            0
            0
            0
            45
            0
            0
            0
            0
            0
            0
        */

        int[] arr1 = {1,2,3};
        System.out.println(arr1);
        // [I@7ad041f3 --> [ = array, I = Integer, @7ad041f3 = #Code
            
        for(int i:arr1){
            System.out.println(i);
        }
        
        int[][] arr2 = new int[3][3];
        int[][] arr3 = {
            {1, 2, 3},
            {1, 2, 3},
            {1, 2, 3}
        };

        for(int i=0; i<arr3.length; i++){
            for(int j=0; j<arr3[i].length; j++){
                System.out.print(arr3[i][j]);
            }
            System.out.println();
        }
        /*
            123
            123
            123
        */

        for(int[] i:arr3){
            for(int j:i){
                System.out.print(j);
            }
            System.out.println();
        }
        /*
            123
            123
            123
        */

        int[][] zarr = new int[3][];
        zarr[0] = new int[2];
        zarr[1] = new int[3];
        zarr[2] = new int[2];
            

    }
}
```
![Image description](/public/4.png)
![Image description](/public/5.png)

## OOP's

![Image description](/public/6.png)

```java
public class Car{
    public String color;
    public String brand;
    public String model;
    private int year;
    private int speed;

    public int getSpeed(){
        return this.speed;
    }

    public void setSpeed(int newSpeed){
        this.speed+=newSpeed;
    }

    public void applyBreak(int applybreak){
        this.speed-=applybreak;
    }

}
```

```java

class Test{
    public static void main(String[] args){
        Car car1 = new Car();
        car1.brand = "Maruti";
        car1.model = "Road phaad denge choree";
        car1.color = "Sky blue";
        // car1.speed = 120;
        /*
            .\Test.java:8: error: speed has private access in Car
                car1.speed = 120;
                    ^
            error
        */

       car1.setSpeed(120);
       System.out.println(car1.getSpeed()); // 120
       car1.applyBreak(10);
       System.out.println(car1.getSpeed()); // 110
       
    }
}
```

```java
public class Animal{
    String name;
    int age;

    public void makeSound(){
        System.out.println("Some Sound");
    }
}
```

```java
public class Cat extends Animal{    // Inheritance
    String breed;

    public void makeSound(){
        System.out.println("Cat Sound");
    }
}
```

```java
class Test{
    public static void main(String[] args){
        Cat cat1 = new Cat();
        cat1.name = "karan";
        cat1.age = 65;
        cat1.breed = "Chutiya";
        cat1.makeSound();   // Cat Sound

        Animal cat2 = new Cat();    // Polymorphism
        cat2.makeSound();   // Cat Sound
        System.out.println(sum(2, 5));
        
    }

    public static int sum(int a, int b){
        return a+b;
    }

    public static int sum(int a, int b){    // Method overloading
        return a+b;
    }

    public static int sum(int a, int b, int c){     // Method overriding
        return a+b+c;
    }

    public static int sum(int ...a){    // Method overriding
        int sum = 0;
        for(int i: a){
            sum+=i;
        }
        return sum;
    }
}
```


## Packages

### Folder `test1`
```java
package test1;

public class Lion{
    public String name;
    public void makeSound(){
        System.out.println("Roar");
    }
}
```

### Folder `test2`
```java
package test2;

public class Lion{
    public String name;
    public void makeSound(){
        System.out.println("Roar");
    }
}
```

```java
import test1.*;
import test2.*;

class Test{
    public static void main(String[] args){
        Lion x = new Lion();
        /*
            .\Test.java:6: error: reference to Lion is ambiguous
                    Lion x = new Lion();
                    ^
            both class test2.Lion in test2 and class test1.Lion in test1 match
            .\Test.java:6: error: reference to Lion is ambiguous
                    Lion x = new Lion();
                                ^
            both class test2.Lion in test2 and class test1.Lion in test1 match
            2 errors
        */
        test1.Lion lion1 = new test1.Lion();
        lion1.name = "Ekansh";
        lion1.makeSound();
    }
}
```

## Constructor
```java
package project.test;

public class Student{
    String name;
    int age;
    int rollNumber;

    // Default constructor
    public Student(){
        this.age = 10;
    }

    // Parameterize constructor
    public Student(String name, int age, int rollNumber){
        this.name = name;
        this.age = age;
        this.rollNumber = rollNumber;
    }
}
```

```java
package project.test;

public class Test{
    public static void main(String[] args){
        Student std = new Student();
        System.out.println(std.age);   // 10
        Student std2 = new Student("Ekansh", 25, 4206);
        System.out.println(std2.name);  // Ekansh
        System.out.println(std2.age);  // 25
    }
}
```

## Inheritance deeply
- `Animal` -> `Animal.Java`
```java
package Animal;

public class Animal{
    public String name;
    public int age;

    public Animal(){
        System.out.println("Parent Constructor");
    }

}
```

- `Animal` -> `Cat.Java`
```java
package Animal;

public class Cat extends Animal{
    public String breed;

    public Cat(){
        // super(); 
        // Hidden LOS always present to call parent class constructor
        // And this statement alwasys be the first statement
        System.out.println("Child Constructor");
    }
}
```

- `MultipleInheritance` -> `Camera.java`
```java
package MultipleInheritance;

public class Camera{
    public void takePicture(){
        System.out.println("Clicking photo..");
    }

    public void powerOn(){
        System.out.println("Turning on..");
    }
}
```

- `MultipleInheritance` -> `MusicPlayer.java`
```java
package MultipleInheritance;

public class MusicPlayer{
    public void playMusic(){
        System.out.println("Playing Music..");
    }

    public void powerOn(){
        System.out.println("Turning on..");
    }
}
```

- `MultipleInheritance` -> `Phone.java`
```java
package MultipleInheritance;

public class Phone{
    public void makeCall(){
        System.out.println("Calling..");
    }

    public void powerOn(){
        System.out.println("Turning on..");
    }
}
```

- `MultipleInheritance` -> `SmartPhone.java`
```java
package MultipleInheritance;

public class SmartPhone extends Camera, Phone, MusicPlayer{

}
/*
    ./MultipleInheritance/SmartPhone.java:3: error: '{' expected
    public class SmartPhone extends Camera, Phone, MusicPlayer{
                                        ^
    1 error
*/

// Java doen't support Multiple Inheritance becz it generates ambiguity, to solve this problem support Interface
```
- `Test.java`
```java
import Animal.*;
import MultipleInheritance.*;

public class Test{
    public static void main(String[] args){
        Cat cat1 = new Cat();
        /*
            Parent Constructor
            Child Constructor
        */
    }

    SmartPhone s1 = new SmartPhone();
    // s1.powerOn();
}
```

## Static Methods
- Static Methods belongs to the class itself rather than an object (instance) of the class.

- `Student` -> `Student.java`

```java
package Student;

public class Student{
    public String name;
    public int age;
    
    public void sayHello(){
        System.out.println("Hello..!");
    }

    public static void sayBye(){
        System.out.println("bye..");
    }
}n
```

```java
import Student.*;

public class Test{
    public static void main(String[] args){
        Student std1 = new Student();
        std1.sayHello();
        std1.sayBye();
        
        Student.sayHello();
        /*
        Test.java:9: error: non-static method sayHello() cannot be referenced from a static context
                Student.sayHello();
                    ^
        1 error
        */
        Student.sayBye();   // bye..
    }
}
```

## Private Constructor
- If want there is not object of class can we created.

```java
package Student;

public class Student{
    public String name;
    public int age;
    
    private Student(){

    }

    public void sayHello(){
        System.out.println("Hello..!");
    }

    public static void sayBye(){
        System.out.println("bye..");
    }
}
```

```java
import Student.*;

public class Test{
    public static void main(String[] args){
        Student std1 = new Student();
        /*
        Test.java:5: error: Student() has private access in Student
                Student std1 = new Student();
                            ^
        1 error
        */

       Student.sayHello();
       /*
       Test.java:13: error: non-static method sayHello() cannot be referenced from a static context
            Student.sayHello();
                    ^
        1 error
       */
        
        Student.sayBye();   // bye..
    }
}
```

- If required only one object can we created of a class (also called as Singleton Patter)

```java
package Student;

public class Student{

    private static Student oneInstance;

    private Student(){

    }

    public static void getInstance(){
        if (oneInstance == null){
            oneInstance = new Student();
        }
        return oneInstance;
    }

}
```

### Important Note points
- Class can't be private
- Protected methods can only be access in extended class

![Image description](/public/7.png)

## Static Keyword
- Static keyword in java is used for Memory Management primarily.
- It can be applied on variables, methods, blocks, and nested classes.
- Static Methods cannot use non-static data members or call non-static method directly.
- `This` and `super` cannot be used in static context.

```java
package Student;

public class Student{
    // static data member
    private static int count = 0;

    // static block
    static {
        System.out.println("static block");
    }

    public Student(){
        count++;
    }

    // static method
    public static int getCount(){
        return count;
    }

}
```

```java
import Student.*;

public class Test{
    public static void main(String[] args){
        Student std1 = new Student();
        Student std2 = new Student();
        Student std3 = new Student();
        Student std4 = new Student();
        System.out.println(Student.getCount());
        /*
            static block
            4
        */
    }
}
```
## Final keyword
- `Final` data members value cannot be changed
- `Final` methods cannot be override
- `Final` classes cannot be extend

```java
package Vehicles;

public class Car{

    private final int accelerate = 200;

    public void changeSpeed(int x){
        accelerate = x;
        /*
        ./Vehicles/Car.java:8: error: cannot assign a value to final variable accelerate
                accelerate = x;
                ^
        1 error
        */
    }

    public int getSpeed(){
        return accelerate;
    }

    public final void airBags(){
        System.out.println("4 air bags..");
    }
}
```

```java
package Vehicles;

public class EvCar extends Car{
    @Override
    public void airBags(){
        System.out.println("2 air bags..");
    }
    /*
    Exception in thread "main" java.lang.IncompatibleClassChangeError: class Vehicles.EvCar overrides final method Vehicles.Car.airBags()
    */
}
```

## Interface
![image description](/public/8.png)

```java
package Interfaces;

public interface Animal{

    int MAX_AGE = 20;
    public abstract void eat();

    void sleep();
    // bydeafult all methods of interface are public abstract

    public void info(){
        System.out.println("info..");
    }
    /*
    ./Interfaces/Animal.java:11: error: interface abstract methods cannot have body
        public void info(){
                        ^
    2 errors
    */

    public static void info(){
        System.out.println("info..");
    }

    public default void run(){
        System.out.println("Animal is running..");
    }
}
```

```java
package Interfaces;

public class Dog implements Animal{

    public void eat(){
        System.out.println("dog is eating..");
    }

    public void sleep(){
        System.out.println("dog is sleeping..");
    }
}
```

```java
import Interfaces.*;

public class Test{
    public static void main(String[] args){
        Dog d1 = new Dog();
        d1.sleep(); // dog is sleeping..
        System.out.println(d1.MAX_AGE); // 20
        System.out.println(Animal.MAX_AGE); // 20
        Animal.info();  // info..
        Dog.info();
        /*
        Test.java:10: error: cannot find symbol
                Dog.info();
                ^
        symbol:   method info()
        location: class Dog
        1 error
        */

       d1.info();
       /*
       Test.java:19: error: cannot find symbol
            d1.info();
                ^
        symbol:   method info()
        location: variable d1 of type Dog
        1 error
       */

        Animal.run();
        /*
        Test.java:30: error: non-static method run() cannot be referenced from a static context
                Animal.run();
                    ^
        1 error
        */

        d1.run();   // Animal is running..
    }
}
```

## Multiple Inheritance

```java
package devices;

public interface Camera{
    void takePicture();
}
```

```java
package devices;

public interface MusicPlayer{
    void playMusic();
    void pauseMusic();
}
```

```java
package devices;

public interface Phone{
    void makeCall();
    void endCall();
}
```

```java
package devices;

public class SmartPhone implements Camera, MusicPlayer, Phone{
    @Override
    public void takePicture(){
        System.out.println("Take picture..");
    }

    @Override
    public void playMusic(){
        System.out.println("playMusic..");
    }

    @Override
    public void pauseMusic(){
        System.out.println("pauseMusic..");
    }

    @Override
    public void makeCall(){
        System.out.println("makeCall..");
    }

    @Override
    public void endCall(){
        System.out.println("endCall..");
    }
}
```

```java
import devices.*;

public class Test{
    public static void main(String[] args){
        SmartPhone s1 = new SmartPhone();
        s1.makeCall();  // makeCall..
        s1.takePicture();   // TakePicture..
        s1.endCall();   // endCall..
    }
}
```

## Inner Classes
![image description](/public/9.png)

### Member Inner Class
```java
package innerClasses;

public class Car{
    private String model;
    private boolean isEngineOn;

    public Car(String model){
        this.model = model;
        this.isEngineOn = false;
    }

    public void getModel(){
        System.out.println(this.model);
    }

    public void getEngineStatus(){
        System.out.println(this.isEngineOn);
    }

    public class Engine{
        public void Start(){
            if(isEngineOn == false){
                isEngineOn = true;
                System.out.printf("%s Engine started..\n", model);
            }
            else{
                System.out.printf("%s Engine is already on..\n", model);
            }
        }
        
        public void stop(){
            if(isEngineOn == true){
                isEngineOn = false;
                System.out.printf("%s Engine stopped..\n", model);
            }
            else{
                System.out.printf("%s Engine is already off..\n", model);
            }
        }
    }
}
```

```java
import innerClasses.*;

public class Test{
    public static void main(String[] args){
        Car c1 = new Car("Range Rover");
        Car.Engine engine = c1.new Engine();
        c1.getModel();  // Range Rover
        c1.getEngineStatus();   // false
        engine.Start();     // Range Rover Engine started..
        c1.getEngineStatus();   // true
    }
}
```

### Static Nested Class
- Video no. 28 pending
```java
```
## Tyeps of ERRORS
![image description](/public/10.png)

![image description](/public/11.png)

![image description](/public/12.png)

```java
public class Test{
    public static void main(String[] args){
        int[] numerators = {10, 20, 100, 30};
        int[] denomerators = {2, 3, 0, 5};
        for(int i = 0;i<numerators.length;i++){
            System.out.println(divide(numerators[i], denomerators[i]));
        }
    }

    public static int divide(int a, int b){
        try{
            return a / b;
        }catch(ArithmeticException e){
            System.out.println(e);
            return -1;
        }
    }
}

/*
    5
    6
    java.lang.ArithmeticException: / by zero
    -1
    6
*/
```

```java
public class Test{
    public static void main(String[] args){
        int[] numerators = {10, 20, 100, 30};
        int[] denomerators = {2, 3, 0, 5};
        for(int i = 0;i<numerators.length;i++){
            System.out.println(divide(numerators[i], denomerators[i]));
        }
    }

    public static int divide(int a, int b){
        try{
            return a / b;
        }catch(ArithmeticException e){
            System.out.println(e);
            return -1;
        }finally{
            System.out.println("finally block");
        }
    }
}

/*
    finally block
    5
    finally block
    6
    java.lang.ArithmeticException: / by zero
    finally block
    -1
    finally block
    6
*/
```

### Add custom exception
```java
public class BankAccount{
    private double balance;

    public BankAccount(double amount){
        this.balance = amount;
    }

    public void withdraw(double amount) throws Exception{
        if(amount < this.balance){
            this.balance-=amount;
        }
        else{
            throw new Exception("Insufficient balance..");
        }
    }

    public double checkBalance(){
        return this.balance;
    }
}
```

```java
public class Test{
    public static void main(String[] args){
        BankAccount b1 = new BankAccount(500);
        // b1.withdraw(600);
        /*
            .\Test.java:4: error: unreported exception Exception; must be caught or declared to be thrown
                    b1.withdraw(600);
                            ^
            1 error
        */
        try{
            b1.withdraw(600);
        }catch(Exception e){
            System.out.println(e);
        }
        System.out.println(b1.checkBalance());
        /*
            java.lang.Exception: Insufficient balance..
            500.0
        */

    }
}
```

### Create Custom Exceptions

```java
public class InsufficientFundsException extends Exception{
    public InsufficientFundsException(){
        super("Insufficient balance");
    }
}
```

```java
public class BankAccount{
    private double balance;

    public BankAccount(double amount){
        this.balance = amount;
    }

    public void withdraw(double amount) throws InsufficientFundsException{
        if(amount < this.balance){
            this.balance-=amount;
        }
        else{
            throw new InsufficientFundsException();
        }
    }

    public double checkBalance(){
        return this.balance;
    }
}
```

```java
public class Test{
    public static void main(String[] args){
        BankAccount b1 = new BankAccount(500);
        // b1.withdraw(600);
        /*
            .\Test.java:4: error: unreported exception Exception; must be caught or declared to be thrown
                    b1.withdraw(600);
                            ^
            1 error
        */
        try{
            b1.withdraw(600);
        }catch(Exception e){
            System.out.println(e);
        }
        System.out.println(b1.checkBalance());
        /*
            InsufficientFundsException: Insufficient balance
            500.0
        */

    }
}
```

## Wrapper Classes
- Wrapper classes convert primitive data types into objects

```java
public class Test{
    public static void main(String[] args){
        int a = 1;  // Premitive variable -> stores in Stack memory
        // Integer b = Integer.valueOf(1); // Autoboxing bydefault can be directly write 
        Integer b = 1;  // Reference variable -> uses stack memory
        int x = b;  // Autounboxing
        Float c = 4.5f;
        Double d = 43.12;
        Boolean e = true;
        Character f = 'a';
        Byte g = 23;
        Short h = 3;
        Long i = 322l;

        System.out.println(Integer.max(2, 4));  // 4
        System.out.println(Integer.min(2, 4));  // 2
        System.out.println(Integer.toBinaryString(5));  // 101
        String str = "3423";
        Integer strInt = Integer.valueOf(str);
    }
}
```

## MATH Library

```java
public class Test{
    public static void main(String[] args){
        int a = 5;
        int b = 7;
        System.out.println(Math.max(a, b));     // 7
        System.out.println(Math.min(a, b));     // 5
        System.out.println(Math.ceil(1.2));     // 2.0
        System.out.println(Math.floor(1.2));    // 1.0
        System.out.println(Math.abs(-11));      // 11
        System.out.println(Math.round(1.2));    // 1
        System.out.println(Math.sqrt(25));      // 5.0
        System.out.println(Math.pow(3, 4));     // 81.0
        System.out.println(Math.log10(100));    // 2.0
        System.out.println(Math.log(5));    // 1.6094379...
        System.out.println(Math.PI);    // 3.141592653589793
        System.out.println((int) (Math.random() * 10));
    }
}
```
## ENUM
- Used where need to define multiple constants
```java
public class Test{
    public static void main(String[] args){
        System.out.println(Day.MONDAY);     // MONDAY
        Day monday = Day.MONDAY;
        System.out.println(monday.ordinal());   // 0 index of MONDAY
        System.out.println(monday.name());      // MONDAY
        System.out.println(monday);     // MONDAY

        Day day = Day.MONDAY;
        String res = switch(day){
            case MONDAY -> "M";
            case TUESDAY -> "T";
            default -> "X";
        };
        System.out.println(res);    // M
    }
}
```

## Generic classes
![image description](/public/13.png)
```java
public class Box<T>{
    private T value;

    public T getValue(){
        return this.value;
    }

    public void setValue(T x){
        this.value = x;
    }
}
```

```java
public class Pair<K, V>{
    
    private K key;

    private V value;

    public Pair(K key, V value){
        this.key = key;
        this.value = value;
    }

    public K getKey(){
        return this.key;
    }

    public V getValue(){
        return this.value;
    }
}
```

```java
public class Test{
    public static void main(String[] args){
        Box<Integer> b1 = new Box<>();
        b1.setValue(43);
        System.out.println(b1.getValue());  // 43

        Pair<String, Integer> p1 = new Pair<>("key", 24);
        System.out.printf("%s -> %d \n", p1.getKey(), p1.getValue());   // key -> 24 
    }
}
```

### Bounded condition
```java
public class Box<T extends Number>{
    private T value;

    public T getValue(){
        return this.value;
    }

    public void setValue(T x){
        this.value = x;
    }
}
```

```java
public class Test{
    public static void main(String[] args){
        Box<String> b1 = new Box<>();

        /*
            Test.java:3: error: type argument String is not within bounds of type-variable T
                    Box<String> b1 = new Box<>();
                        ^
            where T is a type-variable:
                T extends Number declared in class Box
        */
    }
}
```

## Generic constructor of Normal class
```java
public class Box{

    public <T extends Number> Box(T x){
        System.out.println("Generic construtor " + x);
    }

    public <T> void display(T message){
        System.out.println("Generic method " + message);
    }

}
```

```java
public class Test{
    public static void main(String[] args){
        Box b1 = new Box(45.4);     // Generic construtor 45
        b1.display("Hii");  // Generic method Hii
    }
}
```
## Collection

![image description](/public/15.png)
![image description](/public/16.png)
![image description](/public/17.png)

![image description](/public/18.png)

![image description](/public/19.png)

![image description](/public/20.png)

![image description](/public/21.png)

### List
![image description](/public/22.png)

![image description](/public/23.png)

![image description](/public/24.png)

### ArrayList

![image description](/public/25.png)
![image description](/public/26.png)
![image description](/public/27.png)
![image description](/public/28.png)
![image description](/public/29.png)
![image description](/public/30.png)



```java
import java.util.ArrayList;
import java.util.List;
import java.util.Arrays;

public class Test{
    public static void main(String[] args){
        ArrayList<Integer> a1 = new ArrayList<Integer>();
        a1.add(4);
        a1.add(23);
        a1.add(80);
        System.out.println(a1.get(1));  // 23
        System.out.println(a1.size());  // 3
        for(Integer i: a1){
            System.out.println(i);
        }
        /*
            4
            23
            28
        */
       System.out.println(a1.contains(34)); // false
       a1.remove(1);    // [4, 80]
       a1.add(1, 44);   // [4, 44, 80]
       a1.set(1, 33);   // [4, 33, 80]
       System.out.println(a1);

       List<Integer> l1 = Arrays.asList(12, 43, 25);
       System.out.println(l1.getClass().getName());     // java.util.Arrays$ArrayList
       System.out.println(a1.getClass().getName());     // java.util.ArrayList
       // No add or remove allowed

       l1.set(2, 99);
       System.out.println(l1);  // [12, 43, 99]

       List<Integer> l2 = List.of(1,2,3,4);     // Unmodifiable list
    //    l2.set(2, 88);   // Raise ERROR

       // To make list modifiable
       ArrayList<Integer> a2 = new ArrayList<>(l2);
       a2.add(75);
       System.out.println(a2);      // [1, 2, 3, 4, 75]

        a2.remove(Integer.valueOf(1));
        System.out.println(a2);     // [2, 3, 4, 75]

    }
}
```
![image description](/public/26.png)
![image description](/public/27.png)
![image description](/public/28.png)
![image description](/public/29.png)
![image description](/public/30.png)

### Comparator
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Arrays;
import java.util.Comparator;

class MyComparator implements Comparator<Integer>{

    @Override
    public int compare(Integer o1, Integer o2){
        return o2 - o1;
    }
    /*
    return -1 -> o1 is 1st
    return 0 -> o1 == o2
    return 1 -> o2 is 1st
    */
}

class MyStringComparator implements Comparator<String>{

    @Override
    public int compare(String o1, String o2){
        return o1.length() - o2.length();
    }
}

class Student{
    private String name;
    private double gpa;

    public Student(String name, double gpa){
        this.name = name;
        this.gpa = gpa;
    }

    public String getName(){
        return this.name;
    }

    public double getGpa(){
        return this.gpa;
    }
}

class StudentComparator implements Comparator<Student>{

    @Override
    public int compare(Student s1, Student s2){
        if( s1.getGpa() - s2.getGpa() < 0 ) return 1;
        else if( s1.getGpa() - s2.getGpa() > 0 ) return -1;
        else return 0;
    }
}

public class Test{
    public static void main(String[] args){
        List<Integer> a1 = new ArrayList<>();
        a1.add(32);
        a1.add(21);
        a1.add(43);

        a1.sort(null);      // [21, 32, 43]
        a1.sort(new MyComparator());    // [43, 32, 21]

        List<String> a2 = Arrays.asList("banana", "apple", "date");
        a2.sort(null);      // [apple, banana, date]
        a2.sort(new MyStringComparator());      // [date, apple, banana]
        
        // also can we done using lambda expression

        a2.sort((a, b) -> b.length() - a.length());     // [banana, apple, date]

        List<Student> s1 = new ArrayList<>();
        s1.add(new Student("Ekansh", 8.5));
        s1.add(new Student("Tanu", 9.7));
        s1.add(new Student("Pari", 8.1));

        s1.sort(new StudentComparator());

        for(Student i: s1){
            System.out.printf("%s -> %f \n", i.getName(), i.getGpa());
        }
        /*
            Tanu -> 9.700000 
            Ekansh -> 8.500000 
            Pari -> 8.100000 
        */

    }
}
```

## LinkedList
![image description](/public/31.png)
![image description](/public/32.png)
![image description](/public/33.png)

```java
class Node{
    public int value;
    public Node next;

    public Node(int value, Node next){
        this.value = value;
        this.next = next;
    }
}

public class Test{
    public static void main(String[] args){

        Node node1 = new Node(10, null);
        Node node2 = new Node(20, node1);
        Node node3 = new Node(30, node2);

        Node temp = node3;
        while(temp != null){
            System.out.println(temp.value);
            temp = temp.next;
        }
        /*
            30
            20
            10
        */

    }
}
```

```java
import java.util.LinkedList;
import java.util.Arrays;

public class Test{
    public static void main(String[] args){
        LinkedList<Integer> l1 = new LinkedList<>();
        l1.add(10);
        l1.add(34);
        l1.add(25);
        l1.addFirst(16);    // O(1)
        l1.addLast(23);     // O(1)
        System.out.println(l1.get(1));  // O(n)
        l1.remove(1);       // [16, 34, 25, 23]
        l1.removeIf(x -> x%2 == 0);     // [25, 23]
        l1.removeAll(new LinkedList<Integer>(Arrays.asList(25, 23, 14)));
        System.out.println(l1);     // []

    }
}
```
## Vector
![image description](/public/34.png)
![image description](/public/35.png)
![image description](/public/36.png)
![image description](/public/37.png)
![image description](/public/38.png)

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;

public class Test{
    public static void main(String[] args){
        Vector<Integer> v1 = new Vector<>(5, 3);    // initialCapacity, capacityIncrement
        System.out.println(v1.capacity());  // 5
        v1.add(12);
        v1.add(43);
        v1.add(25);
        v1.add(28);
        v1.add(30);
        System.out.println(v1.capacity());  // 5
        v1.add(32);
        System.out.println(v1.capacity());  // 8

    }
}
```

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;
import java.util.ArrayList;


public class Test{
    public static void main(String[] args){
        // ArrayList<Integer> a1 = new ArrayList<>();
        Vector<Integer> a1 = new Vector<>();
        Thread t1 = new Thread(()->{
            for(int i = 0; i < 1000; i++){
                a1.add(i);
            }
        });

        Thread t2 = new Thread(()->{
            for(int i = 0; i < 1000; i++){
                a1.add(i);
            }
        });

        t1.start();
        t2.start();

        try{
            t1.join();
            t2.join();
        }catch(Exception e){
            System.out.println(e);
        }

        System.out.println(a1.size());  

        /*
            1865 -> ArrayList
            2000 -> Vector
        */
    }
}
```

## Stack
![image description](/public/39.png)

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;
import java.util.ArrayList;
import java.util.Stack;


public class Test{
    public static void main(String[] args){
        Stack<Integer> s1 = new Stack<>();
        s1.push(1);
        s1.push(2);
        s1.push(3);
        System.out.println(s1);     // [1, 2, 3]
        System.out.println(s1.pop());   // 3
        System.out.println(s1.peek());  // 2
        System.out.println(s1.isEmpty());   // false
        System.out.println(s1.size());  // 2
        System.out.println(s1);
        System.out.println(s1.search(1));   // 2 - stack indixing starts with 1 and it counts from top

        LinkedList<Integer> s2 = new LinkedList<>();
        s2.addLast(10);
        s2.addLast(20);
        s2.addLast(30);
        System.out.println(s2.getLast());   // 30
        System.out.println(s2.removeLast());    // 30
        System.out.println(s2.size());      // 2
        System.out.println(s2.isEmpty());    // False
    }
}
```

### Important Note:
- `ArrayList` & `LinkedList` are not **thread** and `Vector` &
`Stack` are **thread** safe but compromise with performance so that new collection class in `CopyOnWriteArrayList` comes in role

![image description](/public/40.png)

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;
import java.util.ArrayList;
import java.util.Stack;
import java.util.concurrent.CopyOnWriteArrayList;


public class Test{
    public static void main(String[] args){
        // ArrayList<String> shoppingList = new ArrayList<>();
        /*
            Initial Shopping list: [Milk, Eggs, Bread]
            Milk
            Eggs
            Adding butter while reading..
            Exception in thread "main" java.util.ConcurrentModificationException
                    at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1104)
                    at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1058)
                    at Test.main(Test.java:18)
        */
        CopyOnWriteArrayList<String> shoppingList = new CopyOnWriteArrayList<>();
        shoppingList.add("Milk");
        shoppingList.add("Eggs");
        shoppingList.add("Bread");
        System.out.println("Initial Shopping list: " + shoppingList);

        for(String item: shoppingList){
            System.out.println(item);
            if(item.equals("Eggs")){
                shoppingList.add("Butter");
                System.out.println("Adding butter while reading..");
            }
        }

        System.out.println("Final ShoppingList: " + shoppingList);
    }
}

/*
Initial Shopping list: [Milk, Eggs, Bread]
Milk
Eggs
Adding butter while reading..
Bread
Final ShoppingList: [Milk, Eggs, Bread, Butter]
*/
```

## HashMap

![image description](/public/41.png)
![image description](/public/42.png)
![image description](/public/43.png)
![image description](/public/44.png)
![image description](/public/45.png)
![image description](/public/46.png)
![image description](/public/47.png)
![image description](/public/48.png)
![image description](/public/49.png)
![image description](/public/50.png)
![image description](/public/51.png)
![image description](/public/52.png)
![image description](/public/53.png)
![image description](/public/54.png)
![image description](/public/55.png)
![image description](/public/56.png)
![image description](/public/57.png)
![image description](/public/58.png)
![image description](/public/59.png)
![image description](/public/60.png)
![image description](/public/61.png)
![image description](/public/62.png)
![image description](/public/63.png)
![image description](/public/64.png)
![image description](/public/65.png)
![image description](/public/66.png)
![image description](/public/67.png)
![image description](/public/68.png)
![image description](/public/69.png)
![image description](/public/70.png)
![image description](/public/71.png)
![image description](/public/72.png)
![image description](/public/73.png)
![image description](/public/74.png)
![image description](/public/75.png)

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;
import java.util.ArrayList;
import java.util.Stack;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.HashMap;
import java.util.Set;


public class Test{
    public static void main(String[] args){
        HashMap<Integer, String> map = new HashMap<>();
        map.put(12, "Ekansh");
        map.put(2, "Akshat");
        map.put(32, "Karan");
        System.out.println(map);    // {32=Karan, 2=Akshat, 12=Ekansh}
        System.out.println(map.get(2));     // Akshat
        System.out.println(map.containsKey(2));     // true
        System.out.println(map.containsValue("Akshat"));     // true
        
        Set<Integer> keySet = map.keySet();
        for(Integer i: keySet){
            System.out.println(map.get(i));
        }

        System.out.println(map.remove(2));  // Akshat

        System.out.println(map.get(63));    // null

        System.out.println(map.putIfAbsent(2, "Akshat"));   // null - If already present return null

        System.out.println(map.putIfAbsent(2, "Name"));

    }
}
```

## LinkedHashMap

```java
import java.util.LinkedList;
import java.util.Arrays;
import java.util.Vector;
import java.util.ArrayList;
import java.util.Stack;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.HashMap;
import java.util.Set;
import java.util.LinkedHashMap;
import java.util.Map;


public class Test{
    public static void main(String[] args){
        LinkedHashMap<Integer, String> map = new LinkedHashMap<>(11, 0.3f, true);
        // initialCapacity, loadFactor, accessOrder
        map.put(12, "Ekansh");
        map.put(2, "Akshat");
        map.put(32, "Karan");
        System.out.println(map);    // {12=Ekansh, 2=Akshat, 32=Karan}
        
        System.out.println(map.get(2));

        System.out.println(map.get(12));

        for(Map.Entry<Integer, String> entry : map.entrySet()){
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
        // and the latest used element comes at top
        /*
            32: Karan
            2: Akshat
            12: Ekansh
        */

    }
}
```

## IdentityHashMap

```java
import java.util.IdentityHashMap;
import java.util.HashMap;

public class Test{
    public static void main(String[] args){
        HashMap<String, Integer> map1 = new HashMap<>();
        String key1 = new String("Hello");
        String key2 = new String("Hello");

        System.out.println(key1 == key2);       // false
        System.out.println(key1.equals(key2));  // true

        map1.put(key1, 1);
        map1.put(key2, 2);

        System.out.println(map1);    // {Hello=2} - when new element added check using .equals method
        
        IdentityHashMap<String, Integer> map2 = new IdentityHashMap<>();
        map2.put(key1, 1);
        map2.put(key2, 2);

        System.out.println(map2);    // {Hello=1, Hello=2} - here checks using == operator
    }
}
```

## Comparable
- `Comparator` - used when we write custom logic
- `Comparable` - used where natural sort of ording perform 


```java
import java.util.IdentityHashMap;
import java.util.HashMap;
import java.util.ArrayList;

public class Test{
    public static void main(String[] args){
        ArrayList<Student> arr = new ArrayList<>();
        arr.add(new Student("Aksaht", 9.7));
        arr.add(new Student("Ekansh", 8.1));
        arr.add(new Student("kavya", 9.9));

        System.out.println(arr);    // [{name = 'Aksaht', gpa = 9.7}, {name = 'Ekansh', gpa = 8.1}, {name = 'kavya', gpa = 9.9}]

        arr.sort(null);

        System.out.println(arr);    // [{name = 'kavya', gpa = 9.9}, {name = 'Aksaht', gpa = 9.7}, {name = 'Ekansh', gpa = 8.1}]
    }
}


class Student implements Comparable<Student>{
    private String name;
    private double gpa;

    public Student(String name, double gpa){
        this.name = name;
        this.gpa = gpa;
    }

    @Override
    public int compareTo(Student o){
        return (o.gpa - this.gpa) < 0? -1: 1;
    }

    @Override
    public String toString(){
        return "{name = '"+this.name+"', gpa = "+this.gpa+"}";
    }
}
```
## SortedMap

![image description](/public/77.png)

- Red / Black Tree

```java
import java.util.IdentityHashMap;
import java.util.HashMap;
import java.util.ArrayList;
import java.util.SortedMap;
import java.util.TreeMap;

public class Test{
    public static void main(String[] args){
        SortedMap<Integer, String> tMap = new TreeMap<>();
        tMap.put(32, "Ekansh");
        tMap.put(10, "Akshat");
        tMap.put(42, "Kavya");

        System.out.println(tMap);   // {10=Akshat, 32=Ekansh, 42=Kavya}

        System.out.println(tMap.get(10));   // Akshat
        System.out.println(tMap.containsKey(10));   // true
        System.out.println(tMap.containsValue("Kavya"));    // true
        System.out.println(tMap.firstKey());    // 10
        System.out.println(tMap.lastKey());     // 42
        System.out.println(tMap.headMap(32));   // {10=Akshat} 
        System.out.println(tMap.tailMap(32));   // {32=Ekansh, 42=Kavya}
    }
}
```
## NavigableMap

![image description](/public/78.png)

```java
import java.util.IdentityHashMap;
import java.util.HashMap;
import java.util.ArrayList;
import java.util.SortedMap;
import java.util.TreeMap;
import java.util.NavigableMap;

public class Test{
    public static void main(String[] args){
        NavigableMap<Integer, String> tMap = new TreeMap<>();
        tMap.put(32, "Ekansh");
        tMap.put(10, "Akshat");
        tMap.put(42, "Kavya");

        System.out.println(tMap);   // {10=Akshat, 32=Ekansh, 42=Kavya}

        System.out.println(tMap.lowerKey(32));      // 10
        System.out.println(tMap.ceilingKey(32));    // 32
        System.out.println(tMap.higherEntry(32));   // 42=Kavya
        System.out.println(tMap.descendingMap());   // {42=Kavya, 32=Ekansh, 10=Akshat}
    }
}
```
## ConcurrentHashMap

- thread safe
![image description](/public/79.png)
![image description](/public/80.png)

```java
import java.util.HashMap;

public class Test{
    public static void main(String[] args){
        // System.out.println("Hii");

        HashMap<Integer, String> map = new HashMap<>();
        Thread t1 = new Thread(()->{
            for(int i=0;i<1000;i++){
                map.put(i, "thread1");
            }
        });

        Thread t2 = new Thread(()->{
            for(int i=1000;i<2000;i++){
                map.put(i, "thread1");
            }
        });

        t1.start();
        t2.start();

        try{
            t1.join();
            t2.join();
        }catch(Exception e){
            System.out.println(e);
        }

        System.out.println(map.size());     // 1058
    }
}
```

## ConcurrentSkipListMap
![image description](/public/81.png)
![image description](/public/82.png)

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.HashMap;

public class Test{
    public static void main(String[] args){

        ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();
        ConcurrentSkipListMap<Integer, String> map = new ConcurrentSkipListMap<>();
    }
}
```

## EnumMap
![image description](/public/83.png)

## ImmutableMap
- Unmodifiable map

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.Map;

public class Test{
    public static void main(String[] args){
        Map<String, Integer> map = Map.ofEntries(Map.entry("one", 1), Map.entry("two", 2));
        System.out.println(map.get("one"));     // 1
    }
}
```

## Set

![image description](/public/84.png)
- Similarly LinkedHash (maintains order) and TreeSet (Sorted)

```java
import java.util.HashSet;
import java.util.Set;
import java.util.concurrent.ConcurrentSkipListSet;

public class Test{
    public static void main(String[] args){
        Set<Integer> set = new HashSet<>();
        set.add(23);
        set.add(1);
        set.add(1);
        set.add(12);

        System.out.println(set);    // [1, 23, 12]
        System.out.println(set.contains(12));   // true
        System.out.println(set.remove(12));     // true

        // for thread-safe

        Set<Integer> conSet = new ConcurrentSkipListSet<>();

        // Unmodifiable Set

        Set<Integer> unSet = Set.of(3,24,1);
        System.out.println(unSet);  // [24, 1, 3]
    }
}
```
## CopyOnWriteArraySet (ConcurrentSkipListSet -  also same as it is)
```java
import java.util.concurrent.CopyOnWriteArraySet;
import java.util.Set;
import java.util.concurrent.ConcurrentSkipListSet;

public class Test{
    public static void main(String[] args){
        CopyOnWriteArraySet<Integer> set = new CopyOnWriteArraySet<>();
        set.add(23);
        set.add(3);
        set.add(54);

        for(Integer i: set){
            System.out.println(i);

            if(i == 3) set.add(21);
        }

        System.out.println(set);
    }
}

/*
    23
    3
    54
    [23, 3, 54, 21]
*/
```
## Queue
![image description](/public/85.png)
![image description](/public/86.png)
![image description](/public/87.png)
```java
import java.util.Queue;
import java.util.LinkedList;
import java.util.concurrent.ArrayBlockingQueue;

public class Test{
    public static void main(String[] args){
        // Queue<Integer> q = new Queue<>();
        /*
        throws error becz Queue is an interface
            Test.java:5: error: Queue is abstract; cannot be instantiated
                    Queue<Integer> q = new Queue<>();
                                    ^
            1 error
        */
        Queue<Integer> q = new LinkedList<>();
        q.add(1);

        System.out.println(q.remove());     // 1 (throws exception when there is no element in queue)
        System.out.println(q.poll());       // return null when there is no element in queue
        
        // System.out.println(q.element());     // throws exception when there is no element in queue
        System.out.println(q.peek());       // return null when there is no element in queue

        Queue<Integer> q2 = new ArrayBlockingQueue<>(2);    // Allow passing capacity
        q2.add(1);
        q2.add(2);
        // q2.add(3);   --> throws error
        q2.offer(3);    // not thrown error

        System.out.println(q2);

    }
}
```
## PriorityQueue
![image description](/public/88.png)
- PriorityQueue is implemented as min-heap by default (for natural ordering)
```java
import java.util.Queue;
import java.util.LinkedList;
import java.util.PriorityQueue;

public class Test{
    public static void main(String[] args){
        PriorityQueue<Integer> q = new PriorityQueue<>();
        q.add(10);
        q.add(7);
        q.add(12);
        q.add(23);

        System.out.println(q);  // [7, 10, 12, 23]
        System.out.println(q.peek());   // 7

        while(!q.isEmpty()){
            System.out.println(q.poll());
        }
        /*
            7
            10
            12
            23
        */
    }
}
```
## Deque
![image description](/public/89.png)
![image description](/public/90.png)
![image description](/public/91.png)

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test{
    public static void main(String[] args){
        Deque<Integer> dq = new ArrayDeque<>();
        // Internal Working as Circular Array

        dq.addFirst(23);
        dq.addFirst(66);
        dq.addLast(54);
        
        System.out.println(dq);     // [66, 23, 54]
    }
}
```
## BlockingQueue

![image description](/public/92.png)
```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;


public class Test{
    public static void main(String[] args){
        BlockingQueue<Integer> bq = new ArrayBlockingQueue<>(5);
        // A bounded, blocking queue backed by circular array
        // low memory overhead
        // uses a single lock for enqueue and dequeue operations
        // more thread --> more problem
        Thread producer = new Thread(new Producer(bq));
        Thread consumer = new Thread(new Consumer(bq));

        producer.start();
        consumer.start();

        // Another implementation of BlockingQueue is using a LinkedBlockingQueue
        BlockingQueue<Integer> bq1 = new LinkedBlockingQueue<>();
        // bydefault create an Integer.MAX_VALUE size array
        // Optionaly bounded, backed by LinkedList
        // uses a two separate lock for enqueue and dequeue operations
        // Higher concurrence between producer and consumer

        BlockingQueue<Integer> bq = new PriorityBlockingQueue<>();
        // unbounded
        // default initial capacity 11 and order element acording to their natual ordering or a provided comparator
        // Binary Heap as arrayand can grow dynamically
    }
}

class Producer implements Runnable{

    private BlockingQueue<Integer> bq;

    private int value = 0;

    public Producer(BlockingQueue<Integer> bq){
        this.bq = bq;
    }

    @Override
    public void run(){
        while(true){
            try{
                bq.put(value);
                System.out.println("Producer produced: " + value);
                value++;
                Thread.sleep(1000);
            }catch(Exception e){
                Thread.currentThread().interrupt();
                System.out.println(e);
            }
            
        }
    }
}


class Consumer implements Runnable{

    private BlockingQueue<Integer> bq;

    public Consumer(BlockingQueue<Integer> bq){
        this.bq = bq;
    }

    @Override
    public void run(){
        while(true){
            try{
                Integer value = bq.take();
                System.out.println("Consumer consumed: " + value);
                Thread.sleep(2000);
            }catch(Exception e){
                Thread.currentThread().interrupt();
                System.out.println(e);
            }
            
        }
    }
}


/*
    Producer produced: 0
    Consumer consumed: 0
    Producer produced: 1
    Consumer consumed: 1
    Producer produced: 2
    Producer produced: 3
    Consumer consumed: 2
    Producer produced: 4
    Producer produced: 5
    Consumer consumed: 3
    Producer produced: 6
    Producer produced: 7
    Consumer consumed: 4
    Producer produced: 8
    Producer produced: 9
    Consumer consumed: 5
    Producer produced: 10
    Consumer consumed: 6
    Producer produced: 11
    Consumer consumed: 7
    Producer produced: 12
    Consumer consumed: 8
    Producer produced: 13
    Consumer consumed: 9
    Producer produced: 14
*/
```

## SynchronousQueue

```java
import java.util.concurrent.SynchronousQueue;
import java.util.concurrent.BlockingQueue;


public class Test{
    public static void main(String[] args){
        BlockingQueue<String> bq = new SynchronousQueue<>();
        // each insert operation must wait for a correspondin remove operation by another thread or vice versa
        // it cannot store element, capacity of at most one element

        Thread t1 = new Thread(() -> {
            try{
                System.out.println("Producer is waiting to transfer..");
                bq.put("Hello from Producer");
                System.out.println("Producer has transferred the message");
            }catch(Exception e){
                Thread.currentThread().interrupt();
                System.err.println(e);
            }
        });

        Thread t2 = new Thread(() -> {
            try{
                System.out.println("Consumer is waiting to receive..");
                String message = bq.take();
                System.out.println("Consumer has received the message: " + message);
            }catch(Exception e){
                Thread.currentThread().interrupt();
                System.err.println(e);
            }
        });

        t1.start();
        t2.start();
    }
}

/*
Consumer is waiting to receive..
Producer is waiting to transfer..
Producer has transferred the message
Consumer has received the message: Hello from Producer
*/
```

## DelayQueue

```java
import java.util.concurrent.DelayQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.Delayed;
import java.util.concurrent.TimeUnit;


public class Test{
    public static void main(String[] args){
        BlockingQueue<DelayedTask> bq = new DelayQueue<>();
        // Thread-safe unbounded blocking queue
        // Elements can only be takend from the queue when their delay has expired
        // useful for scheduling tasks to be executed after a certain delay
        // internally priority queue
        try{
            bq.put(new DelayedTask("Task1", 5, TimeUnit.SECONDS));
            bq.put(new DelayedTask("Task2", 3, TimeUnit.SECONDS));
            bq.put(new DelayedTask("Task3", 7, TimeUnit.SECONDS));
        }catch(InterruptedException e){
            Thread.currentThread().interrupt();
        }

        while(!bq.isEmpty()){
            try {
                DelayedTask t = bq.take();
                System.out.println(t.getTaskName());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}

class DelayedTask implements Delayed{
    private final String taskName;
    private final long startTime;

    public DelayedTask(String taskName, long delay, TimeUnit unit){
        this.taskName = taskName;
        this.startTime = System.currentTimeMillis() + unit.toMillis(delay);
    }

    @Override
    public long getDelay(TimeUnit unit){
        long remaining = this.startTime - System.currentTimeMillis();
        return unit.convert(remaining, TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed o){
        if(this.startTime < ((DelayedTask) o).startTime) return -1;
        else if(this.startTime > ((DelayedTask) o).startTime) return 1;
        else return 0;
    }

    public String getTaskName(){
        return this.taskName;
    }
}

/*
    Task2
    Task1
    Task3
*/
```

## ConcurrentLinkedQueue

![image description](/public/93.png)
![image description](/public/94.png)
![image description](/public/95.png)

```java
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.TimeUnit;


public class Test{
    public static void main(String[] args){
        ConcurrentLinkedQueue<String> lq = new ConcurrentLinkedQueue<>();

        Thread producer = new Thread(() -> {
            while(true){
                try{
                    lq.add("Task " + System.currentTimeMillis());
                }catch(Exception e){
                    e.printStackTrace();
                }
            }
        });

        Thread consumer = new Thread(() -> {
            while(true){
                try{
                    System.out.println(lq.poll());
                }catch(Exception e){
                    e.printStackTrace();
                }
            }
        });

        producer.start();
        consumer.start();
    }
}
```