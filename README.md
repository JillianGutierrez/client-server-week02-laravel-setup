# 1. Project Title
Client-Server Week 02: Laravel Setup

# 2. Introduction
* **Brief overview of Laravel:**
Laravel is a web framework built for PHP that makes creating web applications more organized and less time-consuming. Instead of writing everything from scratch, developers can use Laravel's built-in tools to handle common tasks like connecting to a database, managing user requests, and creating web pages. This allows developers to focus more on building the application's features.

* **Importance of Client-Server Technologies:**
Most websites and web applications today rely on client-server technology. When a user opens a website or clicks a button, the client sends a request to the server, and the server processes that request before sending the correct response back. This process makes it possible for users to access information quickly while keeping data stored and managed in one central location.

* **Purpose of the project:**
The purpose of this project is to become familiar with the Laravel framework by setting up a working development environment and exploring its basic structure. It also aims to develop practical skills in using development tools such as Composer, Git, and Visual Studio Code while understanding how a client-server application is prepared before actual development begins.

---

# 3. Objectives
1. **Configure Environment Variables:** Set up and register the XAMPP PHP path (`C:\xampp\php`) in Windows Environment Variables so that `php` commands execute globally within the terminal.
2. **Debug PHP Configuration & Syntax Errors:** Diagnose and fix configuration issues in the `php.ini` file, including resolving `syntax error, unexpected '('` bugs.
3. **Resolve Startup Warnings:** Learn how to properly comment out unneeded dynamic extensions (like `oci8`, `ftp`, `snmp`) in the PHP configuration to ensure a clean command-line output.
4. **Structure Repository Directory:** Organize the project workspace to conform strictly to assignment guidelines, ensuring all required screenshot verification files are properly named and located.
5. **Execute Version Control:** Use Git via PowerShell to initialize a repository, stage files, write professional commit messages, and push the local project to a remote GitHub repository.

---

# 4. Development Environment
* **Operating System:** Windows 11 Pro (64-bit)
* **PHP Version:** 8.2.12
* **Laravel Version:** Laravel Installer 5.31.1
* **Composer Version:** 2.10.2
* **Git Version:** 2.51.0.windows.2
* **MySQL Version:** Ver 14.14 Distrib 5.5.62
* **VS Code Version:** 1.131.0

---

# 5. Installation Steps
1. **Verify PHP Installation:** Add PHP to the system environment variables and check the version.
   ![PHP Version](Screenshots/1php-version.png.png)
2. **Verify Composer:** Check that Composer dependency manager is installed.
   ![Composer Version](Screenshots/2composer-version.png.png)
3. **Verify Git:** Check the installed version of Git version control.
   ![Git Version](Screenshots/4git-version.png.png)
4. **Verify MySQL:** Ensure MySQL is installed and running through XAMPP.
   ![MySQL Version](Screenshots/5mysql-version.png.png)
5. **Open VS Code:** Open the development environment text editor.
   ![VS Code](Screenshots/6vscode.png.png)
6. **Install Laravel:** Check the Laravel installer version.
   ![Laravel Version](Screenshots/3laravel-version.png.png)
7. **Serve Application:** Start the local Laravel development server using the Artisan command.
   ![Artisan Serve](Screenshots/7.artisan-serve.png.png)
8. **View Homepage:** Open a browser to `http://127.0.0.1:8000` to view the running application.
   ![Hello Laravel Homepage](Screenshots/8hello-laravel-homepage.png.png)




---

# 6. Project Structure
* **app/:** Contains the core programming logic and code of the application, including models and controllers.
* **routes/:** Contains all the route definitions for the application, dictating how incoming URLs correspond to application logic (e.g., `web.php`).
* **resources/:** Houses uncompiled assets (such as CSS or JavaScript) and the HTML view files (Blade templates) that users see.
* **public/:** The public-facing entry point for the application. It holds the `index.php` file and compiled assets like images, scripts, and stylesheets.
* **config/:** Contains all of the configuration files that determine how the application behaves.
* **database/:** Contains database migrations (schema definitions), model factories, and seeders for populating the database.

---

# 7. Problems Encountered
1. **Global PHP Command Not Recognized (PATH Issue):** When first trying to run version checks via PowerShell, the terminal threw an error stating that `php` is not recognized as an internal or external command because the XAMPP directory was not globally registered.
2. **Frontend Asset Compilation & `npm run dev` Issues:** Encountered errors or blocks when attempting to run asset compilation commands like `npm run dev` due to missing package dependencies or uninstalled Node.js modules in the fresh project environment.
3. **Laravel Installation & Missing Package Errors:** Struggled to find and install the Laravel installer globally, resulting in persistent red error outputs in the terminal when trying to execute or locate the command.
4. **Configuration Syntax Error in `php.ini`:** While modifying the PHP configuration file, a typographical error caused the terminal to crash or throw an explicit `syntax error, unexpected '('` warning pointing directly to a specific line number.
5. **Missing Module and Extension Warnings:** Running PHP commands triggered multiple warning messages in the terminal indicating that dynamic libraries and modules (such as `ftp`, `snmp`, and various `oci8` drivers) could not be located or loaded.
6. **Git and GitHub Repository Issues:** After deleting my GitHub repository, Git was still connected to the old repository because the local project still contained the hidden `.git` folder. This caused errors when connecting the project to a new GitHub repository.


---

# 8. Solutions
1. **Solution to PHP PATH Issue:** I accessed the Windows Advanced System Settings, opened the Environment Variables panel, and added `C:\xampp\php` into the system Path variable, allowing PowerShell to execute `php` globally.
2. **Solution to `npm run dev` Issues:** I made sure Node.js was available and executed `npm install` within the project terminal to download all required frontend dependencies before attempting to run `npm run dev` again.
3. **Solution to Laravel Installation Errors:** I resolved the red terminal errors by installing the global Laravel installer package properly via Composer (`composer global require laravel/installer`) and making sure Composer's global bin directory was registered in the system path.
4. **Solution to Syntax Error:** I opened the `php.ini` file using a text editor, navigated directly to the line causing the unexpected parenthesis error, and removed the stray character while ensuring proper commenting syntax.
5. **Solution to Module Warnings:** I methodically searched the `php.ini` file for unneeded extensions (`extension=ftp`, `extension=snmp`, etc.) and placed a semicolon (`;`) at the front of each line to comment them out, resulting in a clean output.
6. **Solution to the Git Repository Issue:** I deleted the hidden `.git` folder inside the project directory, reinitialized the repository using `git init`, connected it to the new GitHub repository, and pushed the project again using meaningful commit messages.

---

# 9. Screenshots
* ![PHP Version](Screenshots/1php-version.png,png)
  *Caption: Verifying PHP environment configuration via PowerShell.*
* ![Composer Version](Screenshots/2composer-version.png.png)
  *Caption: Ensuring Composer is installed globally.*
* ![Laravel Version](Screenshots/3laravel-version.png.png)
  *Caption: Checking the Laravel installation.*
* ![Git Version](Screenshots/4git-version.png.png)
  *Caption: Verifying Git version control is ready to use.*
* ![MySQL Version](Screenshots/5mysql-version.png.png)
  *Caption: Ensuring the database service is running.*
* ![VS Code](Screenshots/6vscode.png.png)
  *Caption: The project opened inside the VS Code editor.*
* ![Artisan Serve](Screenshots/7.artisan-serve.png.png)
  *Caption: Running the local Laravel development server.*
* ![Hello Laravel Homepage](Screenshots/8hello-laravel-homepage.png.png)
  *Caption: The Laravel web application rendering successfully in the browser.*

---

# 10. Reflection

Throughout this activity, my hands-on experience building out the Laravel local development environment provided practical insights into what it takes to launch a client-server application from scratch. Initially, dealing with command-line infrastructure hurdles—such as PowerShell failing to natively recognize the `php` command and having to manually configure the system Environment Variables to point to `C:\xampp\php`—showed me how critical it is for system path configurations to be exact. 

The troubleshooting process deepened my technical problem-solving skills. When I encountered unexpected configuration roadblocks, like dealing with frontend package dependencies for `npm run dev`, troubleshooting red terminal errors while trying to find and install the global Laravel installer, resolving the `syntax error, unexpected '('` in the `php.ini` file, clearing out persistent warning messages regarding unmapped modules like `ftp` and `snmp`, and managing Git remote origin sync issues, I learned how crucial careful code inspection and proper workflow execution are in backend development. Furthermore, establishing a precise folder directory structure, capturing the required system version proofs, and managing version control operations via Git and GitHub reinforced the importance of structured documentation.

Understanding Laravel is vital in client-server development because its built-in architecture streamlines request handling, routing, and database management, separating presentation layers from core logic efficiently. The knowledge and debugging resilience I gained during this project will greatly assist me in future software development endeavors.

---

# 11. References
* Composer. (n.d.). *Introduction*. Composer. https://getcomposer.org/doc/00-intro.md
* Git. (n.d.). *Documentation*. Git. https://git-scm.com/doc
* Laravel. (n.d.). *Installation*. Laravel - The PHP Framework For Web Artisans. https://laravel.com/docs
* The PHP Group. (n.d.). *PHP Manual*. PHP: Hypertext Preprocessor. https://www.php.net/manual/en/