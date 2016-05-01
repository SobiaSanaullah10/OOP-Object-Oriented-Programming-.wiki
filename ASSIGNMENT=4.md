#.................. >>>NAME.......SOBIA 
#.................>>> ROLL NO....35
#..................>>> OOP ASSIGNMENT=4:

public class queue {

int []que=new int[10];

    int front;

    int rear;

 // construtor of queue.

  public queue(){

     this.front = -1;

     this.rear =  -1;

      }

  //method of queue.

 void enque(int num){

     if(front == -1)

         front = 0;

         if(rear == 10 - 1 )

         System.out.println("The queue is full so enque is  not possible");

     else

         this.que[++rear]=num;
 }

  public int deque(){

    int num = 0;

    if(front == -1)

{


    System.out.print("queue Empty");

}

else


{

    num=que[front++];

    System.out.println("dequeue num is:="+num+"\n");

}

  return num;

}

 void disply(){

       if(this.front == -1 )

         System.out.println("The queue is empty");

     else

         for( int i = front ; i <=rear ; i++ )

             System.out.print(que[i]+" ");

         }

    public static void main(String[] args) {

         queue obj=new queue();


            obj.enque(15);

            obj.enque(25);

            obj.enque(23);

            obj.enque(6);

            obj.enque(5);

            obj.enque(6);

            obj.enque(20);

            obj.enque(10);

            System.out.println("The stack element before enqueue");

            obj.disply();

            obj.deque();

            System.out.println("The stack element after dequeue");

            obj.disply();
    }
          
