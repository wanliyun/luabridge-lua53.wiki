#main.cpp
	struct Vec2
	{
		Vec2(int x_ = 0, int y_ = 0) :x(x_), y(y_) {}

		int x, y;

		Vec2 operator+(const Vec2 & b)const
		{
			return Vec2(x + b.x, y + b.y);
		}

		Vec2 operator-(const Vec2 & b)const
		{
			return Vec2(x - b.x, y - b.y);
		}

		Vec2 operator * (int v)const
		{
			return Vec2(x * v, y * v);
		}

		Vec2 operator / (int v)const
		{
			return Vec2(x / v, y / v);
		}

		bool operator <(const Vec2 & b)const
		{
			return x < b.x || (x == b.x && y < b.y);
		}
		bool operator ==(const Vec2 & b)const
		{
			return  (x == b.x && y == b.y);
		}

		bool operator <=(const Vec2 & b)const
		{
			return  *this < b || *this == b;
		}
	};



	int main()
	{
		lua_State * L = luaL_newstate();
		luaL_openlibs(L);


		luabridge::getGlobalNamespace(L)
			.beginNamespace("haha")
				.beginClass<Vec2>("Vec2")
					.addConstructor<void(*) (void)>()
					.addData("x", &Vec2::x)
					.addData("y", &Vec2::y)
					.addOperator__add()
					.addOperator__sub()
					.addOperator__mul<int>()
					.addOperator__div<int>()
					.addOperator__eq()
					.addOperator__lt()
					.addOperator__le()
				.endClass();
			;

		luaL_dofile(L, "test.lua");

		return 0;
	}


#test.lua
        a = haha.Vec2()
        b = haha.Vec2()

        a.x = 1
        b.y = 1
        c = a+b
        c = a-b
        c = a * 10
        c = a / 10
        c = a == b
        c = a < b
        c = a<=b
