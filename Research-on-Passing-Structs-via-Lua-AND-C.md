# Sample LUA Files and C Files

As we had outlined in our issue, we were going to be making some sample C files and lua scripts which would showcase how the contents withing C structs cold be modified using Lua. To show the proof of concept, we created our own struct called "chest" which had an integer variable called "coins" which was passed between C and LUA and subsequently modified. 

Here are the details of the code that we implemented: 

### gold.h 

#include "lauxlib.h"
#include "lua.h"
#include "lualib.h"
​
typedef struct chest
{
int coins;
} chest_t;

### gold.c

#include "gold.h"

/*int luaCoinValue(lua_State* L, int b)
{
lua_pushnumber(L, b);
lua_call(L,1, 1);​
int sum = (int)lua_tointeger(L, -1);
lua_pop(L,1);
​return sum;
}*/
​
int main() {
​
  lua_State *L = luaL_newstate();
  luaL_openlibs(L);
  luaL_dofile(L, "sample.lua");
  lua_settop(L, 0);
​
  chest_t* t = malloc(sizeof(chest_t));
​
  t->coins = 0;
​
    printf("value of chest coins is initially is %d\n", t->coins);
      // Push the change function on the top of the lua stack
    lua_getglobal(L, "change");
​
    // Push the argument (t->coins) on the stack 
    lua_pushnumber(L, t->coins);
​
    // call the function with 1 argument, returning a single result. 
    lua_call(L, 1, 1);
​
    // Get the result from the lua stack
    int result = (int)lua_tointeger(L, -1);
    t->coins = result;
    printf ("Result of chest coins after lua is now = %d\n", t->coins);
​
    // Clean up.  If we don't do this last step, we'll leak stack memory.
    lua_pop(L, 1);
​
  return 0;
}

### Lua Script 

change = function(a)
    a = 10;
    return a
end

### Summary of Code

Essentially we created a simple Lua script with a function called "change" that would essentially alter the value of the "coins" variable inside the C struct "chest". In the above code, the value of coins is initially set to "0" but later changes to "10" as the variable gets pushed to the virtual stack from which Lua gets hold of the variable and applies the "change" function to it. 