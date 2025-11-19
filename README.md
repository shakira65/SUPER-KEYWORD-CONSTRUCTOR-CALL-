# SUPER-KEYWORD-CONSTRUCTOR-CALL-

Author- Shakira Murshida 

class A {

    A() {                     // Parent  
        System.out.println("A");
    }
}

class B extends A {

    int x = 10;

    B() {                    // Child  
        super();             // Calling A's constructor
        System.out.println("B");
    }

    void display() {
        System.out.println("Display method in B");
    }
}

class Main {

    public static void main(String[] args) {
        B b = new B();        
        b.display();
    }
}
