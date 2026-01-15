import java.util.Scanner;
class main {
    public static void main(String[] args){

        
        Scanner sc = new Scanner(System.in);
        int myNumber = (int)(Math.random()*100);
        int userNumber = 0; 
       do {
        System.out.println("Guss my number(1-100) : ");
        userNumber = sc.nextInt();
        if(userNumber == myNumber){
            System.out.println("...Correct number");
            break;
        }
        else if (userNumber > myNumber){
            System.out.println("Your number is too large");
            
        }
        else {
            System.out.println("Your number is too small");
        } 
    }   while(userNumber >= 0);
        System.out.println("My number is :");
        System.out.println(myNumber);
       }
}
