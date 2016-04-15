#.................. >>>NAME.......SOBIA 
#.................>>> ROLL NO....35
#..................>>> OOP ASSIGNMENT 2nd:






###  public class stack{
###  public int[] stk=new int[20];
###  public int top;
###  public stack(){
###  this.top=-1;
### }
### public boolean isFull(){
### if(this.top==20-1){
### return true;
### }
### else {
return false;
###} 
### }
public boolean isEmpty(){
### if(this.top==-1)
{
### return true; 
### }
### else
### {
### return false;
### }
### }
### public void main (int number)
### {

###     if(isFull()==true) 
###     {
###         System.out.println("stack is the  full no more element can be added");
###     }
###    else
###     {
        this.top=this.top+1;
###         stk[this.top]=number;
###     }
### }
### public int pop(){
 ###    int number = 0;
###     if(isEmpty()==true)
 ###    {
###         System.out.print("stack is empty, not possible to pop any element in the stack");
 ###    }
###     else
 ###    {
 ###        System.out.print("pop element=");
###         number=this.stk[this.top];
###         this.top=this.top-1;
###         System.out.print(number + " ");
### 
###     }
###     return number;
### }
### public void display(){
###     if(isEmpty()==true)
###     {
 ###        System.out.println("stack is empty No element can  be display");
 ###    }
 ###    else
 ###    {
 ###        System.out.println("\n Display the all stack elements:");
 ###        for(int c=this.top;c>=0;c--) {
 ###            System.out.print(stk[c] + " ");
### 
###         }
 ###        System.out.println();
 ###    }
### }

### public static void main(String[] args)
### {
###     Stack stkObj=new Stack();
 ###    stkObj.push(100);
 ###    stkObj.push(90);
 ###    stkObj.push(80);
 ###    stkObj.push(70);
 ###    stkObj.push(60);
  ###   stkObj.push(50);
 ###    stkObj.display();
 ###    stkObj.pop();
 ###    stkObj.display();
 ###    stkObj.pop();
    
  ###   stkObj.display();
  ###   stkObj.pop();
### }