# Linux Basics – Assignment
## Google link.
https://docs.google.com/document/d/1gsryfCjb5B2PyOF0JXYg9iRofZe6rdT34_GjXqkdiAc/edit?usp=sharing
## 1. Creating & Renaming Files
mkdir test_dir
touch test_dir/example.txt
mv test_dir/example.txt test_dir/renamed_example.txt

## 2. Viewing File Contents
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd

## 3. Searching Patterns
grep root /etc/passwd

## 4. Zip & Unzip
zip -r test_dir.zip test_dir
unzip test_dir.zip -d unzipped_dir

## 5. Download File
wget https://example.com/sample.txt

## 6. File Permissions
touch secure.txt
chmod 444 secure.txt
ls -l secure.txt

## 7. Environment Variables
export MY_VAR="Hello, Linux!"
echo $MY_VAR
# linux-basics-assignment
Linux basic commands assignment for submission.
