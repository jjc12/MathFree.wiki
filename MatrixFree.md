# MatrixFree

This is the MatrixFree's `SquareMatrix` user guide. Displayed below are the functions that the `SquareMatrix` class contains and their usage. When the phrase "an nxn matrix" or "an nx1 vector" is read, it means the matrix has dimension n and the vector has n entries, respectively. The word **Usage** shall define how the method is used outside of the library. The following methods are currently available for `MatrixFree`; by typing `CTRL-F` and copy-pasting the phrase, an elaboration can be found.


* **Initialize a** `SquareMatrix`  
* **Initialize a** `SquareMatrix` **with values of another** `SquareMatrix`  
* **Set an existing** `SquareMatrix` **equal to another** `SquareMatrix`
* **Compare two** `SquareMatrix` **objects**  
* **Get a** `SquareMatrix`'s **values at a row and column position**  
* **Set a** `SquareMatrix`'s **values at a row and column position**  
* **Add two** `SquareMatrix` **objects**  
* **Add a** `SquareMatrix` **to an existing** `SquareMatrix`  
* **Subtract two** `SquareMatrix` **objects**  
* **Subtract a** `SquareMatrix` **from an existing** `SquareMatrix`  
* **Multiply a** `SquareMatrix` **by a real number**  
* **Multiply two** `SquareMatrix` **objects**  
* **Multiply a** `SquareMatrix` **by a vector of size nx1**  
* **Multiply a** `SquareMatrix` **with an existing** `SquareMatrix`  
* **Input values into the** `SquareMatrix` **using the console**  
* **Input values into the** `SquareMatrix` **using a file**  
* **Display a** `SquareMatrix` **on the console**  
* **Get the dimension of a** `SquareMatrix`  
* **Get the transpose of a** `SquareMatrix`  
* **Add a row to another in the same** `SquareMatrix`  
* **Subtract a row from another in the same** `SquareMatrix`  
* **Multiply a row in a** `SquareMatrix`  
* **Swap a row with another in the same** `SquareMatrix`  
* **Get an (n-1)x(n-1) submatrix of a** `SquareMatrix` **by eliminating one row and one column**  
* **Translate a** `vector`  
* **Apply a horizontal shear to a** `vector`  
* **Apply a vertical shear to a** `vector`  
* **Apply a horizontal flip to a** `vector`  
* **Apply a vertical flip to a** `vector`  
* **Apply a squeeze operation to a** `vector`  
* **Apply a rotation to a** `vector`  
* **Get the row echelon form (REF) of a** `SquareMatrix`  
* **Get the row-reduced echelon form (RREF) of a** `SquareMatrix`  
* **Get a determinant of a** `SquareMatrix`  
* **Check if a** `SquareMatrix` **is linearly independent**  
* **Calculate the inverse of a** `SquareMatrix`   
* **Solve Ax = b**  
* **Calculate the null space (kernel) of a** `SquareMatrix`

**Initialize a** `SquareMatrix`

    explicit SquareMatrix(int dimension = 1);
    explicit SquareMatrix(double&& dimension) = delete;
    explicit SquareMatrix(float&& dimension) = delete; 
    explicit SquareMatrix(char&& dimension) = delete; 

> Declare a `SquareMatrix` with an integer dimension. If the dimension is less than one, the `SquareMatrix` will have a dimension of one. The keyword `explicit` means that you must use parentheses to initialize the `SquareMatrix` and not an equal sign. If the dimension is not an integer, the program won't run. This is because the `delete` keyword implies that if the parameter is not an integer, it won't create the function. An exception is `SquareMatrix(-'f')`, or any other `char`, although this will default to `SquareMatrix(1)`.

> **Usage** `SquareMatrix yourMatrix(3);`, `SquareMatrix yourMatrix(-4);`

**Initialize a** `SquareMatrix` **with values of another** `SquareMatrix`

    SquareMatrix(const SquareMatrix& m);  

> Declare a `SquareMatrix` and set it equal to another `SquareMatrix`. The newly-declared matrix will have the same dimensions as the matrix on the right side of the equation.

> **Usage** `SquareMatrix yourMatrix = anotherMatrix;` where `anotherMatrix` is of type `SquareMatrix`. If you attempt the line `SquareMatrix x = x;`, then `x` will be a 1-dimensional zero matrix.

**Set an existing** `SquareMatrix` **equal to another** `SquareMatrix`

    SquareMatrix operator=(const SquareMatrix& m);

> Set a `SquareMatrix` equal to another `SquareMatrix`. The `SquareMatrix` on the left side of the equation will also have the same dimensions as the matrix on the right side of the equation, and all previous data of the matrix on the left-hand side of the equation will be lost.

> **Usage** `sqMatrix_one` = `sqMatrix_two;` **or** `sqMatrix_one` = `sqMatrix_two` = `sqMatrix_three;` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` is of type `SquareMatrix`. Note that the assignment operator `=` works from right-to-left.

**Compare two** `SquareMatrix` **objects**  

    `bool operator==(const SquareMatrix& m) const;`

> For usage with conditionals, i.e. in `if` statements or `for`, while`, or `do-while` loops.

>**Usage** `if(m1 == m2) {std::cout << "These matrices are equal" << std::endl}` where `m1`, `m2` are `SquareMatrix` objects.

**Get a** `SquareMatrix`'s **values at a row and column position**

    `const double& operator()(int i, int j) const`;

> Get a `SquareMatrix`'s values at row `i`, column `j`. If the index is invalid, it will get the value at row 1, column 1.

> **Usage** `double value_at_four_three = sqMatrix(4, 3);` Where `sqMatrix` has dimensions 4 or greater. Note that if the left-hand value is an integer, you may lose some data (namely, the decimals to the right of the decimal point).

**Set a** `SquareMatrix`'s **values at a row and column position**

    double& operator()(int i, int j);

> Change a `SquareMatrix`'s values at row `i`, column `j`. If the index is invalid, it will change the value at row 1, column 1 to the right-hand value.

> **Usage** `sqMatrix(4, 3) = 5;` Where `sqMatrix` has dimensions 4 or greater.

**Add two** `SquareMatrix` **objects**

    SquareMatrix operator+(const SquareMatrix& matrix2) const;

> **Usage** `SquareMatrix newSqMatrix = sqMatrix_one + sqMatrix_two;` **or** `SquareMatrix newSqMatrix = sqMatrix_one + sqMatrix_two + sqMatrix_three;` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the summands differ in dimension, the first summand will be returned.

**Add a** `SquareMatrix` **to an existing** `SquareMatrix`

    SquareMatrix& operator+=(const SquareMatrix& matrix2);

> **Usage** `existingSqMatrix += sqMatrix_one;` **or** `existingSqMatrix = sqMatrix_one += sqMatrix_two;` **or** `SquareMatrix newSqMatrix = sqMatrix_one += sqMatrix_two;` where `existingSqMatrix`, `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the summands differ in dimension, the first summand will be returned. Note that the assignment operator `+=` works from right-to-left.

**Subtract two** `SquareMatrix` **objects**

    SquareMatrix operator-(const SquareMatrix& matrix2) const;

> **Usage** `SquareMatrix newSqMatrix = sqMatrix_one - sqMatrix_two;` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the minuend (sqMatrix_one) differs in dimension from the subtrahend (sqMatrix_two), the minuend will be returned. Also legal is `SquareMatrix newSqMatrix = sqMatrix_one - sqMatrix_two - sqMatrix_three;` where `sqMatrix_three` is a `SquareMatrix` object.


**Subtract a** `SquareMatrix` **from an existing** `SquareMatrix`

    SquareMatrix& operator-=(const SquareMatrix& matrix2);

> **Usage** `existingSqMatrix -= sqMatrix_one;` **or** `existingSqMatrix = sqMatrix_one -= sqMatrix_two;` **or** `SquareMatrix newSqMatrix = sqMatrix_one -= sqMatrix_two;` where `existingSqMatrix`, `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the objects differ in dimension, the minuend (the object to the left of the subtraction operator) will be returned. Note that the assignment operator `-=` works from right-to-left.

**Multiply a** `SquareMatrix` **by a real number**

    SquareMatrix operator*(double scalar);

> **Usage** `SquareMatrix newSqMatrix = sqMatrix_one * 3.2222;` **or** `SquareMatrix newSqMatrix = sqMatrix_one * 3.22 * sqMatrix_two;` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned.

**Multiply two** `SquareMatrix` **objects**

    SquareMatrix operator*(const SquareMatrix& matrix2) const;

> **Usage** `SquareMatrix newSqMatrix = sqMatrix_one * sqMatrix_two;` **or** `SquareMatrix newSqMatrix = sqMatrix_one * sqMatrix_two * sqMatrix_three;` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned.

**Multiply a** `SquareMatrix` **by a vector of size nx1**

    std::vector<double> operator*(std::vector<double> vVec) const;

> **Usage** `std::vector<double> newVector = sqMatrix_one * myVector;` **or** `std::vector<double> newVector = sqMatrix_one * sqMatrix_two * myVector;` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects and `myVector` is a `vector` of doubles. If the `SquareMatrix` and the `vector` differ in dimension, a zero nx1 `vector` will be returned, where n is the dimension of the `SquareMatrix`. 

**Multiply a** `SquareMatrix` **with an existing** `SquareMatrix`

    SquareMatrix& operator*=(const SquareMatrix& matrix2);

> **Usage** `SquareMatrix newSqMatrix = sqMatrix_one *= sqMatrix_two;` **or** `SquareMatrix newSqMatrix = sqMatrix_one *= sqMatrix_two *= sqMatrix_three;` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned. Note that the operator `*=` works from right-to-left.

**Input values into the** `SquareMatrix` **using the console**

		void consoleInput();

> **Usage** `yourMatrix.consoleInput();` where `yourMatrix` is a `SquareMatrix`. If you attempt to input invalid values into the console (i.e. not a `double`), you will be prompted to re-enter a value.

**Input values into the** `SquareMatrix` **using a file**

    void fileInput(const std::string& filename);

> *Make sure the file is in the same directory as your `.cpp` and `.h` files. Also, make sure that only numbers are included in the files, or you'll receive an error. The numbers should be separated by spaces. 

> For example, suppose you had a file (in the same directory as your `.cpp` and `.h` file) called "matfile.txt" with the line "3 4 5 64 4 3 2 2 3 10". Initializing a `SquareMatrix yourMatrix(3)` followed by the line `yourMatrix.txt` would create the matrix with the values `3, 4, 5; 64, 4, 3; 2, 2, 3` (where comma separates row elements and a semicolon indicates a new row). Initializing a `SquareMatrix yourMatrix(4)` followed by the same line creates `3, 4, 5, 64; 4, 3, 2, 2; 3, 0, 0, 0; 0, 0, 0, 0`. Initializing a `SquareMatrix yourMatrix(2)` followed by the same line creates `3, 4; 5, 64;` and discards all other data.

> **Usage** `yourMatrix.fileInput();` where `yourMatrix` is a `SquareMatrix`.

**Display a** `SquareMatrix` **on the console**

    void show() const;

> **Usage** `yourMatrix.show()` where `yourMatrix` is a `SquareMatrix`.

**Get the dimension of a** `SquareMatrix`

    int getDimension() const;

> **Usage** `int theDimension = yourMatrix.getDimension()` where `yourMatrix` is a `SquareMatrix`.

**Get the transpose of a** `SquareMatrix`

    SquareMatrix transpose() const;

> **Usage** `SquareMatrix sqMatrixTranspose = yourMatrix.transpose();` where `yourMatrix` is a `SquareMatrix`.

**Add a row to another in the same** `SquareMatrix`

    SquareMatrix& rowAdd(int rownum1, int rownum2, double multiplier = 1);

> If `rownum1` or `rownum2` is greater than the dimension, or less than one, no operation will be performed. 

> **Usage** `yourMatrix.rowAdd(2, 3, 5);` where `yourMatrix` is a `SquareMatrix` that is adding 5 times row 3 to row 2. Note that the `&` at the beginning implies that `yourMatrix` will be changed.

**Subtract a row from another in the same** `SquareMatrix`

    SquareMatrix& rowNeg(int rownum1, int rownum2, double multiplier = 1);


> If `rownum1` or `rownum2` is greater than the dimension, or less than one, no operation will be performed. 

> **Usage** `yourMatrix.rowNeg(2, 2, 5);` where `yourMatrix` is a `SquareMatrix` that is subtracting 3.2 times row 2 to row 2. Note that the `&` at the beginning implies that `yourMatrix` will be changed.

**Multiply a row in a** `SquareMatrix`

    SquareMatrix& rowMul(int rownum1, double multiplier);

> If `rownum1` is greater than the dimension, or less than one, no operation will be performed. 

> **Usage** `yourMatrix.rowAdd(2, 3, 5);` where `yourMatrix` is a `SquareMatrix` that is adding 5 times row 3 to row 2. Note that the `&` at the beginning implies that `yourMatrix` will be changed.

**Swap a row with another in the same** `SquareMatrix`
 
    SquareMatrix& rowSwap(int rownum1, int rownum2);

> If `rownum1` or `rownum2` is greater than the dimension, or less than one, no operation will be performed. 

> **Usage** `yourMatrix.rowSwap(2, 3);` where `yourMatrix` is a `SquareMatrix` that is swapping row 3 with row 2. `yourMatrix.rowSwap(3, 2)` performs the same effect. Note that the `&` at the beginning implies that `yourMatrix` will be changed.

**Get an (n-1)x(n-1) submatrix of a** `SquareMatrix` **by eliminating one row and one column**

    SquareMatrix submatrix(int row, int column) const;

> Returns a `SquareMatrix` one dimension smaller. If the original dimension was one, it returns a 1-dimensional zero matrix. If the `row` and `column` are greater than the dimension, the submatrix is the original `SquareMatrix`. 

> **Usage** `SquareMatrix subMatrix = existingSqMatrix.submatrix(someint_one, someint_two)` where `existingSqMatrix` is a `SquareMatrix` and `someint_one`, `someint_two` are integers.

**Translate a** `vector`

    static std::vector<double> horizontalShear(double x, double y, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.horizontalShear(7, 6 someVector);` where `someVector` is a `vector` of three `doubles` and it is translated 7 units on the x-axis and 6 units on the y-axis.

**Apply a horizontal shear to a** `vector`

    static std::vector<double> horizontalShear(double multiplier, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.horizontalShear(3, someVector);` where `someVector` is a `vector` of three `doubles` and it is sheared horizontally by a factor of three.

**Apply a vertical shear to a** `vector`

    static std::vector<double> verticalShear(double multiplier, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.verticalShear(3, someVector);` where `someVector` is a `vector` of three `doubles` and it is sheared vertically by a factor of three.


**Apply a horizontal flip to a** `vector`

    static std::vector<double> horizontalFlip(const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.horizontalFlip(someVector);` where `someVector` is a `vector` of three `doubles` and it is reflected across the y-axis.

**Apply a vertical flip to a** `vector`

    static std::vector<double> verticalFlip(double multiplier, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.verticalFlip(someVector);` where `someVector` is a `vector` of three `doubles` and it is reflected across the x-axis.

**Apply a squeeze operation to a** `vector`

    static std::vector<double> squeezeMap(double multiplier, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.squeezeMap(1.2, someVector);` where `someVector` is a `vector` of three `doubles` and it is "squeezed" by a factor of 1.2.

**Apply a rotation to a** `vector`

    static std::vector<double> rotation(double multiplier, const std::vector<double>& myVector);

> Since the function is declared `static`, no `SquareMatrix` object is needed (see below). Note: These are transformations using homogenous co-ordinates, so a 2-dimensional vector (x, y) is re-presented with a three-dimensional vector (x, y, 1). This allows translations. 

> **Usage** `std::vector<double> myNewVector = SquareMatrix.rotation(30, someVector);` where `someVector` is a vector of three `doubles` and it is rotated at a 30-degree angle.

**Get the row echelon form (REF) of a** `SquareMatrix`

    SquareMatrix rowEchelon() const;

> **Usage** `SquareMatrix newSqMatrix = yourMatrix.rowEchelon();` where `yourMatrix` is a `SquareMatrix`.

**Get the row-reduced echelon form (RREF) of a** `SquareMatrix`

    SquareMatrix rowReducedEchelon() const;

> **Usage** `SquareMatrix newSqMatrix = yourMatrix.rowReducedEchelon();` where `yourMatrix` is a `SquareMatrix`.

**Get a determinant of a** `SquareMatrix`

    double getDeterminant();

> Returns the determinant of a `SquareMatrix` of any dimension.

> **Usage** `double determinant = myMatrix.getDeterminant();` where `myMatrix` is a `SquareMatrix`.

**Check if a** `SquareMatrix` **is linearly independent**

   bool isLinearlyIndependent();

> Returns `true` if `SquareMatrix` is linearly independent; false otherwise.

> **Usage** `bool isLI = someSqMatrix.isLinearlyIndependent();` where `someSqMatrix` is a `SquareMatrix`.

**Calculate the inverse of a** `SquareMatrix` 

    SquareMatrix inverse();

> Calculates the inverse of a matrix. If the determinant of the `SquareMatrix` is zero, the inverse doesn't exist, and the result will be the same `SquareMatrix`. 

> **Usage** `SquareMatrix inverseMatrix = mySqMatrix.inverse();`

**Solve Ax = b**

    std::vector<double> xVec(std::vector<double> bVec);

> Finds the solution to the linear system. If the parameter vector has a different number of entries than `SquareMatrix A`'s dimensions, or if there is no solution, the result will be a `vector` with `dimension` number of zeros. If there is more than one solution, the free variable will be set to one, and you'll receive the kernel of the matrix.

> **Usage** `std::vector<double> solutionVector = A.xVec(std::vector<double> {2, 7});` where `A` is a `SquareMatrix`. The `solutionVector` will be in the form 1xn, also known as the transpose of the solution. Alternatively, `std::vector<double> solutionVector = A.xVec(bVec)` where `bVec` is a `vector` of `double`s works.

**Calculate the null space (kernel) of a** `SquareMatrix`

    std::vector<double> nullSpace();

> Solves Ax = 0, except it gives you a non-trivial solution.

> **Usage** `std::vector<double> kernelVector = myMatrix.nullSpace();` where `myMatrix` is a `SquareMatrix`.