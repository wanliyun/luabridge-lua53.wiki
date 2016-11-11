struct Vec2
{
	Vec2(int x_ = 0, int y_ = 0) :x(x_), y(y_) {}

	int x, y;

	static int opAdd(lua_State* L)
	{
		return 0;
	}


	int mopAdd(lua_State* L)
	{
		int n = lua_gettop(L);
		using namespace luabridge;

		Vec2* const a = Userdata::get <Vec2>(L, 1, false);
		Vec2* const b = Userdata::get <Vec2>(L, 2, false);

		Vec2 ret(a->x + b->x, a->y + b->y);
		StackHelper<Vec2, false>::push(L, ret);
		return 1;
	}


	Vec2 doAdd1(const Vec2  a)
	{
		return Vec2(a.x, a.y);
	}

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
			.addFunctionEx("__add", &doAdd)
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