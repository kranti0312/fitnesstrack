import java.util.*;

// ===============================================================
// MODEL CLASSES
// ===============================================================
class User {
    int id;
    String name;
    String email;
    String password;
    String role; // user or admin

    public User(int id, String name, String email, String password, String role) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.password = password;
        this.role = role;
    }
}

class Workout {
    int id;
    int userId;
    String type;
    int duration;
    int calories;
    String date;

    public Workout(int id, int userId, String type, int duration, int calories, String date) {
        this.id = id;
        this.userId = userId;
        this.type = type;
        this.duration = duration;
        this.calories = calories;
        this.date = date;
    }
}

class Goal {
    int id;
    int userId;
    String description;
    String status;

    public Goal(int id, int userId, String description, String status) {
        this.id = id;
        this.userId = userId;
        this.description = description;
        this.status = status;
    }
}


// ===============================================================
// MAIN APPLICATION
// ===============================================================
public class FitnessApp {

    static Scanner sc = new Scanner(System.in);

    // In-memory storage
    static ArrayList<User> users = new ArrayList<>();
    static ArrayList<Workout> workouts = new ArrayList<>();
    static ArrayList<Goal> goals = new ArrayList<>();

    static int userIdCounter = 1;
    static int workoutIdCounter = 1;
    static int goalIdCounter = 1;

    public static void main(String[] args) {

        // Default admin
        users.add(new User(userIdCounter++, "Admin", "admin@fit.com", "admin", "admin"));

        while (true) {
            System.out.println("\n===== ONLINE FITNESS TRACKING APPLICATION =====");
            System.out.println("1. Register");
            System.out.println("2. Login");
            System.out.println("3. Exit");

            System.out.print("Enter choice: ");
            String ch = sc.nextLine();

            switch (ch) {
                case "1": register(); break;
                case "2": login(); break;
                case "3": System.exit(0);
                default: System.out.println("Invalid choice!");
            }
        }
    }

    // ===========================================================
    // USER REGISTRATION
    // ===========================================================
    static void register() {
        System.out.println("\n--- Register User ---");

        System.out.print("Enter Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Email: ");
        String email = sc.nextLine();

        System.out.print("Enter Password: ");
        String pass = sc.nextLine();

        users.add(new User(userIdCounter++, name, email, pass, "user"));
        System.out.println("Registration Successful!");
    }

    // ===========================================================
    // LOGIN
    // ===========================================================
    static void login() {
        System.out.print("Enter Email: ");
        String email = sc.nextLine();

        System.out.print("Enter Password: ");
        String pass = sc.nextLine();

        for (User u : users) {
            if (u.email.equals(email) && u.password.equals(pass)) {
                System.out.println("\nLogin Successful! Welcome " + u.name);

                if (u.role.equals("admin")) adminMenu(u);
                else userMenu(u);
                return;
            }
        }
        System.out.println("Invalid Credentials!");
    }

    // ===========================================================
    // USER MENU
    // ===========================================================
    static void userMenu(User user) {
        while (true) {
            System.out.println("\n===== USER MENU =====");
            System.out.println("1. Log Workout");
            System.out.println("2. View My Workouts");
            System.out.println("3. Set Goal");
            System.out.println("4. View My Goals");
            System.out.println("5. Logout");

            System.out.print("Enter choice: ");
            String ch = sc.nextLine();

            switch (ch) {
                case "1": logWorkout(user); break;
                case "2": viewWorkouts(user); break;
                case "3": setGoal(user); break;
                case "4": viewGoals(user); break;
                case "5": return;
                default: System.out.println("Invalid choice!");
            }
        }
    }

    // ===========================================================
    // ADMIN MENU
    // ===========================================================
    static void adminMenu(User admin) {
        while (true) {
            System.out.println("\n===== ADMIN MENU =====");
            System.out.println("1. View All Users");
            System.out.println("2. Delete User");
            System.out.println("3. Logout");

            System.out.print("Enter choice: ");
            String ch = sc.nextLine();

            switch (ch) {
                case "1": viewAllUsers(); break;
                case "2": deleteUser(); break;
                case "3": return;
                default: System.out.println("Invalid choice!");
            }
        }
    }

    // ===========================================================
    // USER FEATURES
    // ===========================================================
    static void logWorkout(User user) {

        System.out.println("\n--- Log Workout ---");

        System.out.print("Workout Type: ");
        String type = sc.nextLine();

        System.out.print("Duration (minutes): ");
        int duration = Integer.parseInt(sc.nextLine());

        System.out.print("Calories Burned: ");
        int calories = Integer.parseInt(sc.nextLine());

        System.out.print("Date (YYYY-MM-DD): ");
        String date = sc.nextLine();

        workouts.add(new Workout(workoutIdCounter++, user.id, type, duration, calories, date));

        System.out.println("Workout Logged!");
    }

    static void viewWorkouts(User user) {
        System.out.println("\n--- Your Workouts ---");

        boolean found = false;

        for (Workout w : workouts) {
            if (w.userId == user.id) {
                found = true;
                System.out.println("ID: " + w.id + " | " + w.type + " | "
                        + w.duration + " mins | " + w.calories + " cal | " + w.date);
            }
        }

        if (!found) System.out.println("No workouts found.");
    }

    static void setGoal(User user) {
        System.out.println("\n--- Set Goal ---");

        System.out.print("Goal Description: ");
        String desc = sc.nextLine();

        goals.add(new Goal(goalIdCounter++, user.id, desc, "Pending"));

        System.out.println("Goal Added!");
    }

    static void viewGoals(User user) {
        System.out.println("\n--- Your Goals ---");

        boolean found = false;

        for (Goal g : goals) {
            if (g.userId == user.id) {
                found = true;
                System.out.println("ID: " + g.id + " | " + g.description + " | Status: " + g.status);
            }
        }

        if (!found) System.out.println("No goals found.");
    }

    // ===========================================================
    // ADMIN FEATURES
    // ===========================================================
    static void viewAllUsers() {
        System.out.println("\n--- All Users ---");

        for (User u : users) {
            System.out.println("ID: " + u.id + " | " + u.name + " | " + u.email + " | Role: " + u.role);
        }
    }

    static void deleteUser() {
        System.out.print("Enter User ID to Delete: ");
        int id = Integer.parseInt(sc.nextLine());

        boolean removed = users.removeIf(u -> u.id == id);

        if (removed) System.out.println("User Deleted!");
        else System.out.println("User not found!");
    }
}
