#41443131
#作業三
循環鏈結串列 Polynomial
## 解題說明
### 問題描述
這次作業要使用模板和循環鏈結串列完成 Polynomial。程式需要使用 ChainNode、Chain 和 ChainIterator，並完成多項式的輸入、輸出、複製、指定、加法、減法、乘法和代入計算。
### 解題策略
1. 使用 ChainNode 儲存資料和下一個節點的位置。
2. 使用 header node 建立循環鏈結串列。
3. 使用 ChainIterator 走訪串列中的節點。
4. 使用 Polynomial 儲存多項式的係數和指數。
5. 加法和減法比較指數，乘法將兩邊的項目互相相乘，再合併相同指數的項目。
## 程式實作
以下是完整程式碼：
```cpp
#include<iostream>
#include<cmath>
using namespace std;

template<class T>
class ChainNode
{
public:
	T data;
	ChainNode<T>* link;
	ChainNode(const T& data = T(), ChainNode<T>* link = 0)
		: data(data), link(link) {}
};

template<class T>
class ChainIterator
{
private:
	ChainNode<T>* current;
public:
	ChainIterator(ChainNode<T>* current = 0) : current(current) {}
	T& operator*() const { return current->data; }
	ChainIterator<T>& operator++()
	{
		current = current->link;
		return *this;
	}
	bool operator!=(const ChainIterator<T>& right) const
	{
		return current != right.current;
	}
	bool operator==(const ChainIterator<T>& right) const
	{
		return current == right.current;
	}
};

template<class T>
class Chain
{
private:
	ChainNode<T>* header;
public:
	typedef ChainIterator<T> iterator;

	Chain()
	{
		header = new ChainNode<T>;
		header->link = header;
	}

	Chain(const Chain<T>& x)
	{
		header = new ChainNode<T>;
		header->link = header;
		for (iterator it = x.Begin(); it != x.End(); ++it)
			InsertBack(*it);
	}

	~Chain()
	{
		Clear();
		delete header;
	}

	Chain<T>& operator=(const Chain<T>& x)
	{
		if (this != &x)
		{
			Clear();
			for (iterator it = x.Begin(); it != x.End(); ++it)
				InsertBack(*it);
		}
		return *this;
	}

	iterator Begin() const { return iterator(header->link); }
	iterator End() const { return iterator(header); }

	void InsertBack(const T& value)
	{
		ChainNode<T>* newNode = new ChainNode<T>(value);
		ChainNode<T>* current = header;
		while (current->link != header)
			current = current->link;
		newNode->link = header;
		current->link = newNode;
	}

	void Clear()
	{
		ChainNode<T>* current = header->link;
		while (current != header)
		{
			ChainNode<T>* next = current->link;
			delete current;
			current = next;
		}
		header->link = header;
	}
};

template<class T>
struct Term
{
	T coef;
	int exp;
	Term(T coef = 0, int exp = 0) : coef(coef), exp(exp) {}
};

template<class T>
class Polynomial;

template<class T>
istream& operator>>(istream& in, Polynomial<T>& x);

template<class T>
ostream& operator<<(ostream& out, const Polynomial<T>& x);

template<class T>
class Polynomial
{
private:
	Chain<Term<T>> terms;

	void AddTerm(T coef, int exp)
	{
		if (coef == 0)
			return;

		Chain<Term<T>> result;
		bool added = false;
		for (typename Chain<Term<T>>::iterator it = terms.Begin();
			it != terms.End(); ++it)
		{
			if (!added && exp > (*it).exp)
			{
				result.InsertBack(Term<T>(coef, exp));
				added = true;
			}
			if ((*it).exp == exp)
			{
				coef += (*it).coef;
				if (coef != 0)
					result.InsertBack(Term<T>(coef, exp));
				added = true;
			}
			else
				result.InsertBack(*it);
		}
		if (!added && coef != 0)
			result.InsertBack(Term<T>(coef, exp));
		terms = result;
	}

public:
	Polynomial() {}
	Polynomial(const Polynomial<T>& a) : terms(a.terms) {}

	const Polynomial<T>& operator=(const Polynomial<T>& a)
	{
		if (this != &a)
			terms = a.terms;
		return *this;
	}

	~Polynomial() {}

	friend istream& operator>> <T>(istream& in, Polynomial<T>& x);
	friend ostream& operator<< <T>(ostream& out, const Polynomial<T>& x);

	Polynomial<T> operator+(const Polynomial<T>& b) const
	{
		Polynomial<T> result(*this);
		for (typename Chain<Term<T>>::iterator it = b.terms.Begin();
			it != b.terms.End(); ++it)
			result.AddTerm((*it).coef, (*it).exp);
		return result;
	}

	Polynomial<T> operator-(const Polynomial<T>& b) const
	{
		Polynomial<T> result(*this);
		for (typename Chain<Term<T>>::iterator it = b.terms.Begin();
			it != b.terms.End(); ++it)
			result.AddTerm(-(*it).coef, (*it).exp);
		return result;
	}

	Polynomial<T> operator*(const Polynomial<T>& b) const
	{
		Polynomial<T> result;
		for (typename Chain<Term<T>>::iterator it1 = terms.Begin();
			it1 != terms.End(); ++it1)
			for (typename Chain<Term<T>>::iterator it2 = b.terms.Begin();
				it2 != b.terms.End(); ++it2)
				result.AddTerm((*it1).coef * (*it2).coef,
					(*it1).exp + (*it2).exp);
		return result;
	}

	float Evaluate(float x) const
	{
		float result = 0;
		for (typename Chain<Term<T>>::iterator it = terms.Begin();
			it != terms.End(); ++it)
			result += (*it).coef * pow(x, (*it).exp);
		return result;
	}
};

template<class T>
istream& operator>>(istream& in, Polynomial<T>& x)
{
	int n;
	in >> n;
	x.terms.Clear();
	for (int i = 0; i < n; i++)
	{
		T coef;
		int exp;
		in >> coef >> exp;
		x.AddTerm(coef, exp);
	}
	return in;
}

template<class T>
ostream& operator<<(ostream& out, const Polynomial<T>& x)
{
	bool first = true;
	for (typename Chain<Term<T>>::iterator it = x.terms.Begin();
		it != x.terms.End(); ++it)
	{
		if (!first && (*it).coef > 0)
			out << "+";
		out << (*it).coef;
		if ((*it).exp != 0)
			out << "x^" << (*it).exp;
		first = false;
	}
	if (first)
		out << "0";
	return out;
}

int main()
{
	Polynomial<float> a, b;
	float x;
	int choice;

	cout << "A: ";
	cin >> a;
	cout << "B: ";
	cin >> b;

	while (true)
	{
		cout << "\n========== 選單 ==========" << endl;
		cout << "1. 計算 A + B" << endl;
		cout << "2. 計算 A - B" << endl;
		cout << "3. 計算 A * B" << endl;
		cout << "4. 計算 A(x)" << endl;
		cout << "5. 計算 B(x)" << endl;
		cout << "6. 重新輸入 A、B" << endl;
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
			cout << "A + B = " << a + b << endl;
			break;
		case 2:
			cout << "A - B = " << a - b << endl;
			break;
		case 3:
			cout << "A * B = " << a * b << endl;
			break;
		case 4:
			cout << "請輸入 x: ";
			cin >> x;
			cout << "A(" << x << ") = " << a.Evaluate(x) << endl;
			break;
		case 5:
			cout << "請輸入 x: ";
			cin >> x;
			cout << "B(" << x << ") = " << b.Evaluate(x) << endl;
			break;
		case 6:
			cout << "重新輸入多項式 A: ";
			cin >> a;
			cout << "重新輸入多項式 B: ";
			cin >> b;
			break;
		default:
			cout << "請重新輸入！" << endl;
		}
	}
	return 0;
}
```
## 效能分析
假設第一個多項式有 n 項，第二個多項式有 m 項。
1. Chain 走訪所有節點的時間複雜度是 $O(n)$。
2. 多項式加法和減法需要走訪兩個多項式，時間複雜度約為 $O(n+m)$。
3. 多項式乘法需要將兩邊的項目互相相乘，基本時間複雜度為 $O(nm)$。
4. 儲存一般多項式的空間複雜度是 $O(n)$，乘法結果最多有 nm 個項目，所以乘法空間約為 $O(nm)$。
## 測試與驗證
### 測試資料
輸入多項式 A：
```text
3
3 2
2 1
1 0
```
輸入多項式 B：
```text
2
4 1
5 0
```
### 測試結果
選擇加法：
```text
A + B = 3x^2+6x^1+6
```
選擇減法：
```text
A - B = 3x^2-2x^1-4
```
選擇乘法：
```text
A * B = 12x^3+23x^2+14x^1+5
```
輸入 x 等於 2：
```text
A(2) = 17
B(2) = 13
```
### 編譯與執行指令
```shell
$ g++ -std=c++17 Homework3.cpp -o Homework3
$ ./Homework3
```
## 申論及開發報告
這次使用循環鏈結串列，是因為不需要像陣列一樣先決定資料大小。header node 可以讓空串列和一般串列使用相同的方式處理。
這次比較需要注意的是，循環串列的最後不是空指標，而是連回 header。ChainIterator 可以使用 Begin 和 End 走訪節點，因此 Polynomial 不需要直接處理節點的連結。
這份作業和前一份使用陣列的作業不同，這次是把多項式資料放在鏈結串列的節點中。完成後，我對模板和循環鏈結串列的使用比較熟悉。
