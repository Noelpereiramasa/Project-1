# Project-1
import java.util.*;

public class SmartTaskManager {

    static final int MAX = 100;

    static String[] tasks = new String[MAX];     
    static String[] priorities = new String[MAX];

    static Queue<Integer> queue = new LinkedList<>();
    static Stack<Integer> stack = new Stack<>();      
    static int count = 0;

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n===== SMART TASK MANAGER =====");
            System.out.println("1. Add Task");
            System.out.println("2. Process Task");
            System.out.println("3. Undo Last Processed Task");
            System.out.println("4. View Pending Tasks");
            System.out.println("5. Display All Tasks");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");

            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {

                case 1:
                    if (count >= MAX) {
                        System.out.println("Task limit reached!");
                        break;
                    }

                    System.out.print("Enter Task Name: ");
                    tasks[count] = sc.nextLine();

                    System.out.print("Enter Priority (High/Medium/Low): ");
                    priorities[count] = sc.nextLine();

                    queue.add(count);  
                    count++;

                    System.out.println("Task Added Successfully!");
                    break;

                case 2:
                    if (queue.isEmpty()) {
                        System.out.println("No tasks to process!");
                    } else {
                        int index = queue.remove();   
                        stack.push(index);             

                        System.out.println("Processed Task: "
                                + tasks[index] + " | Priority: " + priorities[index]);
                    }
                    break;

                case 3:
                    if (stack.isEmpty()) {
                        System.out.println("Nothing to undo!");
                    } else {
                        int index = stack.pop();
                        queue.add(index);   

                        System.out.println("Undo Successful! Task Re-added: "
                                + tasks[index]);
                    }
                    break;

                case 4:
                    if (queue.isEmpty()) {
                        System.out.println("No pending tasks.");
                    } else {
                        System.out.println("\nPending Tasks:");
                        for (int index : queue) {
                            System.out.println(tasks[index] +
                                    " | Priority: " + priorities[index]);
                        }
                    }
                    break;

                case 5:
                    if (count == 0) {
                        System.out.println("No tasks added yet.");
                    } else {
                        System.out.println("\nAll Tasks:");
                        for (int i = 0; i < count; i++) {
                            System.out.println((i + 1) + ". "
                                    + tasks[i] + " | Priority: " + priorities[i]);
                        }
                    }
                    break;

                case 6:
                    System.out.println("Exiting Program...");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }1

        } while (choice != 6);

        sc.close();
    }
}
<img width="427" height="443" alt="Screenshot 2026-02-12 132549" src="https://github.com/user-attachments/assets/69badc16-6960-4195-bb68-5dbe7263fe3a" />
<img width="396" height="605" alt="Screenshot 2026-02-12 133429" src="https://github.com/user-attachments/assets/3e7e8d91-e249-4a97-81a7-9ced12895d49" />
