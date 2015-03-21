# MatrixFree

Welcome to MatrixFree's `SquareMatrix` user guide. Displayed blow are the functions that the `SquareMatrix` class contains and their usage.  

**Initialize a** `SquareMatrix`

    explicit SquareMatrix(int dimension = 1);
    explicit SquareMatrix(double&& dimension) = delete;
    explicit SquareMatrix(float&& dimension) = delete;  

Declare a `SquareMatrix` with an integer dimension. If the dimension is less than one, the `SquareMatrix` will have a dimension of one. The keyword `explicit` means that you must use parentheses to initialize the `SquareMatrix` and not an equal sign. If the dimension is not an integer, the program won't run. This is because the `delete` keyword on the last two functions implies that if the parameter is not an integer, it won't create the function.

**How to do it** `SquareMatrix yourMatrix(3)`; `SquareMatrix(-4)`

**Initialize a** `SquareMatrix` **with values of another** `SquareMatrix`

    SquareMatrix(const SquareMatrix& m);  

Declare a `SquareMatrix` and set it equal to another `SquareMatrix`. The newly-declared matrix will have the same dimensions as the matrix on the right side of the equation.

**How to do it** `SquareMatrix yourMatrix = anotherMatrix` where `anotherMatrix` is of type `SquareMatrix`. If you attempt the line `SquareMatrix x = x`, then `x` will be a 1-dimensional zero matrix.

**Set an existing** `SquareMatrix` **equal to another** `SquareMatrix`

    SquareMatrix operator=(const SquareMatrix& m);
Set a `SquareMatrix` equal to another `SquareMatrix`. The `SquareMatrix` on the left side of the equation will also have the same dimensions as the matrix on the right side of the equation.

**How to do it** `sqMatrix_one` = `sqMatrix_two` **or** `sqMatrix_one` = `sqMatrix_two` = `sqMatrix_three` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` is of type `SquareMatrix`. Note that the assignment operator `=` works from right-to-left.

**Get a** `SquareMatrix`'s **values at a row and column position**

    const double& operator()(int i, int j) const;
Get a `SquareMatrix`'s values at row `i`, column `j`. If the index is invalid, it will get the value at row 1, column 1.

**How to do it** `double value_at_four_three = sqMatrix(4, 3)` Where `sqMatrix` has dimensions 4 or greater. Note that if the left-hand value is an integer, you may lose some data (namely, the decimals to the right of the decimal point).

**Set a** `SquareMatrix`'s **values at a row and column position**

    double& operator()(int i, int j);
Change a `SquareMatrix`'s values at row `i`, column `j`. If the index is invalid, it will change the value at row 1, column 1 to the right-hand value.

**How to do it** `sqMatrix(4, 3) = 5` Where `sqMatrix` has dimensions 4 or greater.

**Add two** `SquareMatrix` **objects**

    SquareMatrix operator+(const SquareMatrix& matrix2) const;

**How to do it** `SquareMatrix newSqMatrix = sqMatrix_one + sqMatrix_two` **or** `SquareMatrix newSqMatrix = sqMatrix_one + sqMatrix_two + sqMatrix_three` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the summands differ in dimension, the first summand will be returned.

**Add a** `SquareMatrix` **to an existing** `SquareMatrix`

    SquareMatrix& operator+=(const SquareMatrix& matrix2);

**How to do it** `existingSqMatrix += sqMatrix_one` **or** `existingSqMatrix = sqMatrix_one += sqMatrix_two` **or** `SquareMatrix newSqMatrix = sqMatrix_one += sqMatrix_two` where `existingSqMatrix`, `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the summands differ in dimension, the first summand will be returned. Note that the assignment operator `+=` works from right-to-left.

**Subtract two** `SquareMatrix` **objects**

    SquareMatrix operator-(const SquareMatrix& matrix2) const;

**How to do it** `SquareMatrix newSqMatrix = sqMatrix_one - sqMatrix_two` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the minuend (sqMatrix_one) differs in dimension from the subtrahend (sqMatrix_two), the minuend will be returned. Also legal is `SquareMatrix newSqMatrix = sqMatrix_one - sqMatrix_two - sqMatrix_three` where `sqMatrix_three` is a `SquareMatrix` object.


**Subtract a** `SquareMatrix` **from an existing** `SquareMatrix`

    SquareMatrix& operator-=(const SquareMatrix& matrix2);

**How to do it** `existingSqMatrix -= sqMatrix_one` **or** `existingSqMatrix = sqMatrix_one -= sqMatrix_two` **or** `SquareMatrix newSqMatrix = sqMatrix_one -= sqMatrix_two` where `existingSqMatrix`, `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the objects differ in dimension, the minuend (the object to the left of the subtraction operator) will be returned. Note that the assignment operator `-=` works from right-to-left.

**Multiply a** `SquareMatrix` **by a real number**

    SquareMatrix operator*(double scalar);

**How to do it** `SquareMatrix newSqMatrix = sqMatrix_one * 3.2222` **or** `SquareMatrix newSqMatrix = sqMatrix_one * 3.22 * sqMatrix_two` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned.

**Multiply two** `SquareMatrix` **objects**

    SquareMatrix operator*(const SquareMatrix& matrix2) const;

**How to do it** `SquareMatrix newSqMatrix = sqMatrix_one * sqMatrix_two` **or** `SquareMatrix newSqMatrix = sqMatrix_one * sqMatrix_two * sqMatrix_three` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned.

**Multiply a** `SquareMatrix` **by a vector of size nx1**

    std::vector<double> operator*(std::vector<double> vVec) const;

**How to do it** `std::vector<double> newVector = sqMatrix_one * myVector` **or** `std::vector<double> newVector = sqMatrix_one * sqMatrix_two * myVector` where `sqMatrix_one`, `sqMatrix_two` are `SquareMatrix` objects and `myVector` is a `vector` of doubles. If the `SquareMatrix` and the `vector` differ in dimension, a zero nx1 `vector` will be returned, where n is the dimension of the `SquareMatrix`. 

**Multiply a** `SquareMatrix` **with an existing** `SquareMatrix`

    SquareMatrix& operator*=(const SquareMatrix& matrix2);

**How to do it** `SquareMatrix newSqMatrix = sqMatrix_one *= sqMatrix_two` **or** `SquareMatrix newSqMatrix = sqMatrix_one *= sqMatrix_two *= sqMatrix_three` where `sqMatrix_one`, `sqMatrix_two`, and `sqMatrix_three` are `SquareMatrix` objects. If the objects differ in dimension, the multiplier (the object to the left of the multiply operator) will be returned. Note that the operator `*=` works from right-to-left.

**You can combine multiple operands together!**

Examples (where all of the following are `SquareMatrix` objects) include

1. `SquareMatrix m5 = m1 + m2 - m3 * m4;`
2. `SquareMatrix m5 = m1 + m2 - m3 * m4;`

If you attempt to perform one of the above binary operands on a newly created object you will receive an error. For example, the line

1. `SquareMatrix m5 = m5 + m5;`

will cause a runtime error (meaning the program will compile but not finish running).

*		//allows the user to input values into the matrix.
		void consoleInput();
		void fileInput(std::string filename);

*		//displays the matrix on the console
		void Show() const;

*		//gets dimension of matrix
		int getDimension() const;

*		//returns transpose
		SquareMatrix Transpose() const;

*		//row operations; multiplier multiplies rownum2 and performs
		//a specific operation and modifies the SAME matrix.
		SquareMatrix& rowAdd(int rownum1, int rownum2, double multiplier = 1);
		SquareMatrix& rowNeg(int rownum1, int rownum2, double multiplier = 1);
		SquareMatrix& rowMul(int rownum1, double multiplier);
		SquareMatrix& rowSwap(int rownum1, int rownum2);

*		//obtain submatrix by eliminating row, column
		SquareMatrix Submatrix(int row, int column) const;

*		//transformations for 2d matrices
		SquareMatrix horizontalShear(double multiplier) const;
		SquareMatrix verticalShear(double multiplier) const;
		SquareMatrix horizontalFlip(double multiplier) const;
		SquareMatrix verticalFlip(double multiplier) const;
		SquareMatrix squeezeMap(double multiplier) const;
		SquareMatrix rotation(double angle) const;

*		//row reduce the matrix
		SquareMatrix rowEchelon() const;
		SquareMatrix reducedRowEchelon() const;

*		//determinant for nxn square matrices
		//calculates it recursively
		double getDeterminant();

*		//returns true if matrix contains L.I. columns
		//false if a column is a multiple of another.
		bool isLinearlyIndependent();

*		//calculates the inverse of matrix
		//returns original if no inverse exists
		SquareMatrix inverse();

*		//given an nx1 vector b
		//calculates x-transpose in Ax = b
		std::vector<double> xVec(std::vector<double> bVec);