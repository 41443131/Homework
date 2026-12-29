# 41443131

# Homework 4

# 作業四

## 解題說明

### 問題描述

這次作業要使用 linked list 實作稀疏矩陣。稀疏矩陣裡面大部分的資料都是 0，所以程式只儲存非零的資料，這樣可以減少使用的空間。

每個節點有 row、col、value、rowLink 和 colLink。rowLink 用來連接同一列的節點，colLink 用來連接同一欄的節點。header 用來記錄矩陣的列數、欄數和非零項目數量。

### 解題策略

1. 建立 header、rowHead 和 colHead。
2. 讀入每個非零項目，依照 rowLink 放入正確的列。
3. 再依照 colLink 放入正確的欄。
4. 加法和減法找到相同位置後進行計算。
5. 乘法使用左邊矩陣的列和右邊矩陣的欄進行計算。
6. 轉置時交換每個節點的 row 和 col。
7. 如果計算結果為 0，就刪除該節點。

## 程式實作

以下是本次作業的完整程式碼：

```cpp
#include<iostream>
using namespace std;

class Matrix;

class MatrixNode
{
	friend Matrix;
	friend istream& operator>>(istream& in, Matrix& m);
	friend ostream& operator<<(ostream& out, const Matrix& m);
private:
	int row;
	int col;
	int value;
	MatrixNode* rowLink;
	MatrixNode* colLink;

	MatrixNode(int r = 0, int c = 0, int v = 0)
	{
		row = r;
		col = c;
		value = v;
		rowLink = 0;
		colLink = 0;
	}
};

class Matrix
{
private:
	MatrixNode* header;
	MatrixNode** rowHead;
	MatrixNode** colHead;
	int rows;
	int cols;
	int terms;

	void makeEmpty(int r, int c)
	{
		rows = r;
		cols = c;
		terms = 0;
		header = new MatrixNode(rows, cols, terms);
		rowHead = new MatrixNode*[rows];
		colHead = new MatrixNode*[cols];

		for (int i = 0; i < rows; i++)
			rowHead[i] = 0;
		for (int i = 0; i < cols; i++)
			colHead[i] = 0;
	}

	void deleteNodes()
	{
		if (rowHead != 0)
		{
			for (int i = 0; i < rows; i++)
			{
				MatrixNode* current = rowHead[i];
				while (current != 0)
				{
					MatrixNode* next = current->rowLink;
					delete current;
					current = next;
				}
			}
		}
		delete[] rowHead;
		delete[] colHead;
		delete header;
	}

	MatrixNode* find(int r, int c) const
	{
		MatrixNode* current = rowHead[r];
		while (current != 0 && current->col <= c)
		{
			if (current->col == c)
				return current;
			current = current->rowLink;
		}
		return 0;
	}

	void insertNode(int r, int c, int v)
	{
		if (v == 0)
			return;

		MatrixNode* newNode = new MatrixNode(r, c, v);

		if (rowHead[r] == 0 || rowHead[r]->col > c)
		{
			newNode->rowLink = rowHead[r];
			rowHead[r] = newNode;
		}
		else
		{
			MatrixNode* current = rowHead[r];
			while (current->rowLink != 0 && current->rowLink->col < c)
				current = current->rowLink;
			newNode->rowLink = current->rowLink;
			current->rowLink = newNode;
		}

		if (colHead[c] == 0 || colHead[c]->row > r)
		{
			newNode->colLink = colHead[c];
			colHead[c] = newNode;
		}
		else
		{
			MatrixNode* current = colHead[c];
			while (current->colLink != 0 && current->colLink->row < r)
				current = current->colLink;
			newNode->colLink = current->colLink;
			current->colLink = newNode;
		}

		terms++;
		header->value = terms;
	}

	void removeNode(int r, int c)
	{
		MatrixNode* target = find(r, c);
		if (target == 0)
			return;

		if (rowHead[r] == target)
			rowHead[r] = target->rowLink;
		else
		{
			MatrixNode* current = rowHead[r];
			while (current->rowLink != target)
				current = current->rowLink;
			current->rowLink = target->rowLink;
		}

		if (colHead[c] == target)
			colHead[c] = target->colLink;
		else
		{
			MatrixNode* current = colHead[c];
			while (current->colLink != target)
				current = current->colLink;
			current->colLink = target->colLink;
		}

		delete target;
		terms--;
		header->value = terms;
	}

	void addValue(int r, int c, int v)
	{
		MatrixNode* target = find(r, c);
		if (target != 0)
		{
			target->value += v;
			if (target->value == 0)
				removeNode(r, c);
		}
		else
			insertNode(r, c, v);
	}

public:
	Matrix(int r = 0, int c = 0)
	{
		makeEmpty(r, c);
	}

	Matrix(const Matrix& m)
	{
		makeEmpty(m.rows, m.cols);
		for (int i = 0; i < m.rows; i++)
		{
			MatrixNode* current = m.rowHead[i];
			while (current != 0)
			{
				insertNode(current->row, current->col, current->value);
				current = current->rowLink;
			}
		}
	}

	~Matrix()
	{
		deleteNodes();
	}

	Matrix& operator=(const Matrix& m)
	{
		if (this != &m)
		{
			deleteNodes();
			makeEmpty(m.rows, m.cols);
			for (int i = 0; i < m.rows; i++)
			{
				MatrixNode* current = m.rowHead[i];
				while (current != 0)
				{
					insertNode(current->row, current->col, current->value);
					current = current->rowLink;
				}
			}
		}
		return *this;
	}

	Matrix operator+(const Matrix& b) const
	{
		Matrix result(*this);
		if (rows != b.rows || cols != b.cols)
			return Matrix();

		for (int i = 0; i < b.rows; i++)
		{
			MatrixNode* current = b.rowHead[i];
			while (current != 0)
			{
				result.addValue(current->row, current->col, current->value);
				current = current->rowLink;
			}
		}
		return result;
	}

	Matrix operator-(const Matrix& b) const
	{
		Matrix result(*this);
		if (rows != b.rows || cols != b.cols)
			return Matrix();

		for (int i = 0; i < b.rows; i++)
		{
			MatrixNode* current = b.rowHead[i];
			while (current != 0)
			{
				result.addValue(current->row, current->col, -current->value);
				current = current->rowLink;
			}
		}
		return result;
	}

	Matrix operator*(const Matrix& b) const
	{
		if (cols != b.rows)
			return Matrix();

		Matrix result(rows, b.cols);
		for (int i = 0; i < rows; i++)
		{
			MatrixNode* left = rowHead[i];
			while (left != 0)
			{
				MatrixNode* right = b.colHead[left->col];
				while (right != 0)
				{
					result.addValue(i, right->col,
						left->value * right->value);
					right = right->colLink;
				}
				left = left->rowLink;
			}
		}
		return result;
	}

	Matrix Transpose() const
	{
		Matrix result(cols, rows);
		for (int i = 0; i < rows; i++)
		{
			MatrixNode* current = rowHead[i];
			while (current != 0)
			{
				result.insertNode(current->col, current->row, current->value);
				current = current->rowLink;
			}
		}
		return result;
	}

	bool SameSize(const Matrix& b) const
	{
		return rows == b.rows && cols == b.cols;
	}

	bool CanMultiply(const Matrix& b) const
	{
		return cols == b.rows;
	}

	friend istream& operator>>(istream& in, Matrix& m);
	friend ostream& operator<<(ostream& out, const Matrix& m);
};

istream& operator>>(istream& in, Matrix& m)
{
	int r, c, n;
	in >> r >> c >> n;
	if (!in)
		return in;

	m.deleteNodes();
	m.makeEmpty(r, c);

	for (int i = 0; i < n; i++)
	{
		int row, col, value;
		in >> row >> col >> value;
		if (row >= 0 && row < r && col >= 0 && col < c)
			m.addValue(row, col, value);
	}
	return in;
}

ostream& operator<<(ostream& out, const Matrix& m)
{
	out << m.rows << " " << m.cols << " " << m.terms << endl;
	for (int i = 0; i < m.rows; i++)
	{
		MatrixNode* current = m.rowHead[i];
		while (current != 0)
		{
			out << current->row << " " << current->col << " "
				<< current->value << endl;
			current = current->rowLink;
		}
	}
	return out;
}

int main()
{
	Matrix a, b;
	int choice;

	cout << "輸入矩陣 A (列 欄 非零數量，接著輸入 row col value):" << endl;
	cin >> a;
	cout << "輸入矩陣 B (列 欄 非零數量，接著輸入 row col value):" << endl;
	cin >> b;

	while (true)
	{
		cout << "\n========== 選單 ==========" << endl;
		cout << "1. 顯示 A" << endl;
		cout << "2. 顯示 B" << endl;
		cout << "3. 計算 A + B" << endl;
		cout << "4. 計算 A - B" << endl;
		cout << "5. 計算 A * B" << endl;
		cout << "6. 顯示 A 的轉置" << endl;
		cout << "7. 重新輸入 A、B" << endl;
		cout << "0. 結束程式" << endl;
		cout << "請選擇功能: ";
		cin >> choice;

		if (choice == 0)
		{
			cout << "程式結束。" << endl;
			break;
		}

		switch (choice)
		{
		case 1:
			cout << a;
			break;
		case 2:
			cout << b;
			break;
		case 3:
			if (!a.SameSize(b))
				cout << "矩陣大小不符合。" << endl;
			else
				cout << a + b;
			break;
		case 4:
			if (!a.SameSize(b))
				cout << "矩陣大小不符合。" << endl;
			else
				cout << a - b;
			break;
		case 5:
			if (!a.CanMultiply(b))
				cout << "矩陣大小不符合。" << endl;
			else
				cout << a * b;
			break;
		case 6:
			cout << a.Transpose();
			break;
		case 7:
			cout << "重新輸入矩陣 A:" << endl;
			cin >> a;
			cout << "重新輸入矩陣 B:" << endl;
			cin >> b;
			break;
		default:
			cout << "請重新輸入！" << endl;
		}
	}
	return 0;
}
```

程式使用 rowHead 找每一列的第一個節點，使用 colHead 找每一欄的第一個節點。同一個節點會同時接到列和欄的鏈結串列中。

在刪除節點時，程式會先從 rowLink 和 colLink 中移除，最後才釋放記憶體，避免同一個節點被刪除兩次。

## 效能分析

假設矩陣有 r 列、c 欄和 n 個非零項目。

1. 走訪所有非零項目的時間複雜度是 O(n)。
2. 轉置需要走訪所有非零項目，所以時間複雜度是 O(n)。
3. 加法和減法需要處理兩個矩陣的非零項目，時間大約是 O(n+m)。
4. 乘法會將左邊矩陣的列和右邊矩陣的欄互相計算，基本時間複雜度約為 O(nm)。
5. 節點和 rowHead、colHead 使用的空間複雜度是 O(n+r+c)。

## 測試與驗證

### 測試案例

輸入矩陣 A：

```text
3 3 4
0 0 1
0 2 2
2 1 3
2 2 4
```

輸入矩陣 B：

```text
3 3 3
0 0 2
1 1 1
2 2 3
```

矩陣 A 為：

```text
1 0 2
0 0 0
0 3 4
```

矩陣 B 為：

```text
2 0 0
0 1 0
0 0 3
```

### 測試結果

選擇 3 計算 A + B：

```text
3 3 5
0 0 3
0 2 2
1 1 1
2 1 3
2 2 7
```

選擇 4 計算 A - B：

```text
3 3 5
0 0 -1
0 2 2
1 1 -1
2 1 3
2 2 1
```

選擇 5 計算 A * B：

```text
3 3 4
0 0 2
0 2 6
2 1 3
2 2 12
```

選擇 6 計算 A 的轉置：

```text
3 3 4
0 0 1
1 2 3
2 0 2
2 2 4
```

以上結果和手動計算的結果相同。不同大小的矩陣進行加法、減法或乘法時，程式也會顯示錯誤訊息。重新輸入和結束程式的功能可以正常使用。

### 編譯與執行指令

```shell
$ g++ -std=c++17 Homework4.cpp -o Homework4
$ ./Homework4
```

### 結論

1. 程式可以正確輸入和輸出稀疏矩陣。
2. 程式可以完成矩陣加法、減法、乘法和轉置。
3. rowLink 和 colLink 都能正確連接矩陣節點。
4. 測試結果和手動計算的結果相同。

## 申論及開發報告

這次使用 linked list 是因為稀疏矩陣中有很多 0，只儲存非零資料可以減少空間使用量。

rowLink 和 colLink 的用途不同。rowLink 是讓程式可以依照列走訪，colLink 是讓程式可以依照欄走訪。矩陣乘法需要找欄的資料，所以 colLink 很重要。

header 可以記錄矩陣的大小和非零項目數量。rowHead 和 colHead 則可以找到每一列和每一欄的開頭，讓程式比較容易處理資料。

這次比較容易出錯的地方是記憶體釋放。同一個節點同時被 rowLink 和 colLink 使用，但是只能刪除一次，所以程式使用 rowLink 走訪所有節點並釋放記憶體。

和一般二維陣列相比，鏈結串列的寫法比較複雜，但是矩陣很稀疏時可以省下儲存 0 的空間。透過這次作業，我更了解稀疏矩陣和鏈結串列的使用方式。

### 可改進的地方

目前程式的節點插入和搜尋還需要走訪鏈結串列，如果資料很多，速度會變慢。之後可以改成使用更好的搜尋方式，或在插入時記錄更多位置，減少重複走訪。

另外，現在的錯誤處理比較簡單，只會顯示矩陣大小不符合。之後可以再檢查輸入的列、欄和數值是否正確，讓程式更完整。
