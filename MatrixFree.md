# MatrixFree

Welcome to the MatrixFree user guide. Displayed blow are the functions that the MatrixFree class contains and their usage.  

**Initialize a matrix**

    explicit SquareMatrix(int dimension = 1);  
Declare a `SquareMatrix` with an integer dimension. If the dimension is less than one, the `SquareMatrix` will have a dimension of one. If the dimension is not an integer, the program won't run. The keyword `explicit` means that you must use parentheses to initialize the matrix and not an equal sign.

Legal: `SquareMatrix yourMatrix(3)`; `SquareMatrix(-4)`  
Illegal: `SquareMatrix yourMatrix(2.5)`; `SquareMatrix yourMatrix = 4`

**Initialize a matrix to another matrix's values**

    SquareMatrix(const SquareMatrix& m);  
Declare a `SquareMatrix` and set it equal to another matrix. The newly-declared matrix will have the same dimensions as the matrix on the right side of the equation.

Legal: `SquareMatrix yourMatrix = anotherMatrix` where `anotherMatrix` is of type `SquareMatrix`  
Illegal: `SquareMatrix yourMatrix = notASqMatrix` **or** `SquareMatrix yourMatrix(someDimension) = anyObject` where `someDimension` is an integer, `notASqMatrix` is not a `SquareMatrix` object, and `anyObject` is any object type (even a `SquareMatrix`)

*		//assignment operator overload
		SquareMatrix operator=(const SquareMatrix& m);

*		//accessor operator overload
		//gets value at position - NOT index
		//returns value 0 if out of bounds.
		const double& operator()(int i, int j) const;

*		//mutator operator overload
		//sets value at position - NOT index
		//returns false if out of bounds.
		double& operator()(int i, int j);

*		//other operator overloads.
		SquareMatrix operator+(const SquareMatrix& matrix2) const;
		SquareMatrix& operator+=(const SquareMatrix& matrix2);
		SquareMatrix operator-(const SquareMatrix& matrix2) const;
		SquareMatrix& operator-=(const SquareMatrix& matrix2);
		SquareMatrix operator*(double scalar);
		SquareMatrix operator*(const SquareMatrix& matrix2) const;
		std::vector<double> operator*(std::vector<double> vVec) const;
		SquareMatrix& operator*=(const SquareMatrix& matrix2);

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