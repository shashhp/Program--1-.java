# Program--1-.java

import java.util.Scanner;
class Calculator{
      public double calculate(double a, double b, String operation)
      {
         double result;
         switch (operation){
                case "add":
                      result = a+b;
                      break;
                case "sub":
                      result = a-b;
                      break;
                case "mul":
                      result = a*b;
                      break;
                case "div":
                      if(b==0){
                        System.out.println("Error: Division by zero not allowed");
                        return 0;
                      }
                      result = a/b;
                      break;
                default:
                      System.out.println("Invalid operation type");
                      return 0;
         }
         return result;
      }
}

public class Main{
       public static void main(String args[]){
         Scanner sc=new Scanner(System.in);
         System.out.println("Enter first number (a): ");
         double a=sc.nextDouble();
         System.out.println("Enter first number (b): ");
         double b=sc.nextDouble();
         System.out.println("Enter operation (add/sub/mul/div): ");
         String operation=sc.next();

         Calculator calc=new Calculator();
         double answer=calc.calculate(a,b,operation);
         System.out.println("Result = " + answer);
         sc.close();
       }
}
