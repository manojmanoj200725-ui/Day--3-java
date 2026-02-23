# Day--3-java
Java (swap)
import java.util.Scanner;

public class SwapNumbers {
    public static void main(String[] args) {
        int a, b, temp;

        Scanner sc = new Scanner(System.in);

        System.out.println("Enter first number:");  
        a = sc.nextInt();
        System.out.println("a=" + a);
        
         System.out.println("Enter second number:");
        b = sc.nextInt();
         System.out.println("b = " + b);

        System.out.println("Before Swapping:"
        );

        // Swapping logic
        temp = a;
        a = b;
        b = temp;

        System.out.println("After Swapping:");
         System.out.println("a=" + a);
        System.out.println("b = " + b);

    }
}
