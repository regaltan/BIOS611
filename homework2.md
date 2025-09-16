## Question 1: --it 
-i keeps STDIN open
-t allocates a pseudo terminal
tty stands for teletypewriter, electromechanical terminals use by unix in the early stages. A teletypewriter was first created for deaf people to interact with. Teleprinters took off in the early 1900s. Convincing, modern evidence for atoms dates to ~1905–1913 (Einstein/Perrin), i.e., ~110–120 years—much newer than telegraphy/teleprinters.


## Question 2: Global and local variable scope When the function local is used, the variables x and y are created in a temporary space called local enviorment. These variables can only be used within that local environment. In the second piece of code where the function local isn't used, the variables x and y are created in the main environment called the global environment. These variables can be used throughout the current environment and also within other local environments (unless there's an override of these same variables in a local environment). 


## Question 3: - The 1st for loop runs 10 times. Each time, it adds a function object (function() i) to the list. It does not add the value of i. - These functions don't capture the value of i at the moment they are created. They just hold a reference to the variable i in the global environment. - After the 1st loop finishes, the final value of i is 10. - The 2nd for loop then runs. It executes each of the 10 functions from the list. When each function is called, it looks up the current value of i, which is now 10, and returns it. Modified code: list_of_functions <- list() for (i in 1:10) { list_of_functions <- c( list_of_functions, (function(i) function() i)(i) ##### <-- change ) } for (f in list_of_functions) print(f()) 


## Question 4: How {} is parsed In a for or while loop, the code inside {} is executed immediately and repeatedly for each iteration of the loop. The code runs inside the current environment. Any variables it creates will remain in that environment after the loop is finished. In a function, the code inside {} is not executed when the function is defined. It is only executed later when the function is explicitly called. The code runs in a new, temporary environment that is created just for that function call. Any variables it creates exist only inside that temporary environment and are destroyed when the function finishes. 


## Question 5:
with_list <- function(data_list, expr) {
  attach(data_list)
  on.exit(detach(data_list))
  expr
}

q <- 7
result <- with_list(list(x=10, y=100), {
  x + y + q
})

print(result)
print(exists("x"))

I am using attach() and detach() system to temporarily make the values from the input list available for a calculation.


## Question 6:
`%mid%` <- function(a,b) (a + b)/2;
z <- c(1,2,3) %mid% c(9,9,9)
z

The rule to have in mind is vectorization. R performs element-wise operations. 
Intead of trying to add two vectors in a complex way, R pairs them up.

- It takes the first element of a (1) and the first element of b (9) and calculates their midpoint (5.0).
- It takes the second element of a (2) and the second element of b (9) and calculates their midpoint (5.5).
- It takes the third element of a (3) and the third element of b (9) and calculates their midpoint (6.0).

- Why add backticks when we use %mid%?
In R, names that start and end with % are special; they can be used as infix operators (meaning you can put them between two values, like 5 + 10). Because the % character has this special meaning, you must quote the function name with backticks (``) during the definition so that R understands you are creating a new function with a special name, not trying to perform some other operation. You don't need the backticks when you use the operator.

The answer, z is:
The output of the code is the vector c(5.0, 5.5, 6.0), which is the result of the element-wise midpoint calculation.



## Question 7:
apt:
apt (Advanced Package Tool) is the package manager for the Debian/Ubuntu OS. Its job is to install, update, and remove system-level software and utilities from Ubuntu's official software repositories. It can be used to install core tools like git, text editor, or even the R and Python languages themselves onto the base system.

pip
pip is the official package manager for the Python programming language. It installs Python-specific libraries (packages) from the Python Package Index (PyPI). pip is used to add functionality to Python, for example, installing data science libraries like pandas or machine learning frameworks like scikitlearn, pytorch.

install.packages
install.packages is the built-in function that serves as the package manager for the R programming language. It downloads and installs R-specific packages from the Comprehensive R Archive Network (CRAN). This command can be run directly in the R console to add packages like tidyverse or ggplot2 to your R environment.