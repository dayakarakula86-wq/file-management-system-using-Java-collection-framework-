# file-management-system-using-Java-collection-framework-
import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Scanner;

public class FileManagementSystem {
    private static final Scanner sc = new Scanner(System.in);
    private static final ArrayList<File> files = new ArrayList<>();

    public static void main(String[] args) {
        int choice;

        do {
            System.out.println("\n===== FILE MANAGEMENT SYSTEM =====");
            System.out.println("1. Create a file");
            System.out.println("2. Display files");
            System.out.println("3. Search for a file");
            System.out.println("4. Delete a file");
            System.out.println("5. Display file information");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");

            while (!sc.hasNextInt()) {
                System.out.print("Enter a valid number: ");
                sc.next();
            }
            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1:
                    createFile();
                    break;
                case 2:
                    displayFiles();
                    break;
                case 3:
                    searchFile();
                    break;
                case 4:
                    deleteFile();
                    break;
                case 5:
                    displayFileInfo();
                    break;
                case 6:
                    System.out.println("Exiting File Management System.");
                    break;
                default:
                    System.out.println("Invalid choice. Try again.");
            }
        } while (choice != 6);

        sc.close();
    }

    private static void createFile() {
        System.out.print("Enter file name (include extension, e.g. notes.txt): ");
        String name = sc.nextLine().trim();

        if (name.isEmpty()) {
            System.out.println("File name cannot be empty.");
            return;
        }

        File file = new File(name);
        try {
            if (file.createNewFile()) {
                files.add(file);
                System.out.println("File created successfully: " + file.getAbsolutePath());
            } else {
                System.out.println("File already exists: " + file.getAbsolutePath());
                addIfMissing(file);
            }
        } catch (IOException e) {
            System.out.println("Unable to create file: " + e.getMessage());
        }
    }

    private static void displayFiles() {
        File folder = new File(".");
        File[] folderFiles = folder.listFiles();

        System.out.println("\nFiles in the current folder:");
        if (folderFiles == null) {
            System.out.println("Unable to read the folder.");
            return;
        }

        int count = 0;
        for (File file : folderFiles) {
            if (file.isFile()) {
                System.out.println("- " + file.getName());
                count++;
            }
        }
        if (count == 0) {
            System.out.println("No files found.");
        }
    }

    private static void searchFile() {
        System.out.print("Enter the file name to search: ");
        String name = sc.nextLine().trim();
        File file = new File(name);

        if (file.exists() && file.isFile()) {
            System.out.println("File found: " + file.getAbsolutePath());
        } else {
            System.out.println("File not found.");
        }
    }

    private static void deleteFile() {
        System.out.print("Enter the file name to delete: ");
        String name = sc.nextLine().trim();
        File file = new File(name);

        if (!file.exists() || !file.isFile()) {
            System.out.println("File not found.");
        } else {
            System.out.print("Are you sure you want to delete " + name + "? (yes/no): ");
            String confirmation = sc.nextLine().trim();

            if (confirmation.equalsIgnoreCase("yes")) {
                if (file.delete()) {
                    files.removeIf(f -> f.getAbsolutePath().equals(file.getAbsolutePath()));
                    System.out.println("File deleted successfully.");
                } else {
                    System.out.println("Could not delete the file.");
                }
            } else {
                System.out.println("Delete cancelled.");
            }
        }
    }

    private static void displayFileInfo() {
        System.out.print("Enter the file name: ");
        String name = sc.nextLine().trim();
        File file = new File(name);

        if (file.exists() && file.isFile()) {
            System.out.println("\nFile Information");
            System.out.println("Name: " + file.getName());
            System.out.println("Path: " + file.getAbsolutePath());
            System.out.println("Size: " + file.length() + " bytes");
            System.out.println("Readable: " + file.canRead());
            System.out.println("Writable: " + file.canWrite());
            System.out.println("Last modified: " + file.lastModified());
        } else {
            System.out.println("File not found.");
        }
    }

    private static void addIfMissing(File file) {
        for (File existing : files) {
            if (existing.getAbsolutePath().equals(file.getAbsolutePath())) {
                return;
            }
        }
        files.add(file);
    }
}
