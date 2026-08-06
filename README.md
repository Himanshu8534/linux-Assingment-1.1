# linux-Assingment-1.1

# 📌 Overview

This assignment covers basic Linux commands such as directory management, file handling, text manipulation, and file operations using the terminal (without any text editor).

# 🎯 Objectives

Understand Linux directory structure

Practice file and directory operations

Learn basic commands like mkdir, rm, cp, mv, ls, head, tail, sed

Work with file content without using any editor


# 📂 Tasks Performed

1️⃣ Directory Operations


Checked current working directory using pwd

Created a directory named linux

Created subdirectory Assignment-01 inside linux

Created directory /tmp/dir1 without changing current location

Created nested directories using single command:

/tmp/dir1/dir2/dir3

Deleted directory dir3

2️⃣ File Operations

Created empty file using touch

Added content using echo

Appended content without overwriting

Created another file with predefined content

Inserted content at the beginning of file without using editor

Added multiple lines to file

3️⃣ File Content Viewing

Displayed:

Top 5 lines using head

Bottom 2 lines using tail

Specific line using sed

Range of lines using sed

4️⃣ Listing Content

Listed all files including hidden files using ls -a

Listed only files using  find /tmp -type f

Listed only directories using  find /tmp -type f

5️⃣ File Management

Copied files using cp

Copied file with a new name

Renamed file using mv

Moved file to another directory

Cleared file content without deleting file ( ex: > /tmp/dir1/dir2/chauhan.copy )

Deleted file using rm

🛠️ Commands Used

Command               Description
pwd                   Show current directory
mkdir               	Create directory
rm -r	                Remove directory
touch	                Create empty file
echo	                Add content to file
head	                Show top lines
tail	                Show bottom lines
sed	                  Stream editor for text
ls	                  List directory content
find	                Search files/directories
cp	                  Copy files
mv	                  Move/Rename files
