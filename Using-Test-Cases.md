# Prerequisites
In order to use test cases, you should understand the [[Test Case Format|Test-Case-Format]].

It is important to have the latest version of the test cases on your local machine.

+ [Clone this repository](https://help.github.com/articles/cloning-a-repository/).
+ If this repository has been updated since you cloned, [Fetch or Merge this repository](https://help.github.com/articles/fetching-a-remote/).

# Without Using Automated Testers
If you don't want to use an automated tester, or there is no automated tester for your language of choice, you can still use the test cases.

+ Navigate to the directory that contains your code.  For example:
```shell
$ cd /PATH/TO/YOUR/CODE
```
+ Run your code with one of the test cases.  
  + If you use Python, it may look something like this:
  ```shell
  $ python your_script.py /PATH/TO/TEST/CASES/input_whatever_1_1.txt
  ```
  + If you use Java, it may look something like this:
  ```shell
  $ java -cp /PATH/TO/YOUR/CLASSES YourSolution /PATH/TO/TEST/CASES/input_whatever_1_1.txt
  ```
+ Look at the output of your solution.  It may look something like this:
```shell
5
```
+ Look at the *corresponding* expected output for the test case.  Like this:
```shell
$ cat /PATH/TO/TEST/CASES/output_whatever_1_1.txt
5
```
+ If *your* output matches the *expected* output, congratulations.  If not, you may need to adjust your code.

# With Automated Testers
If you want to use an automated tester, you can test multiple test cases with a single command.

Since each tester is unique, you will need to follow the instructions on the tester page.  [Here's a directory of testers](https://github.com/beaunus/stanford-algs/tree/master/tester).