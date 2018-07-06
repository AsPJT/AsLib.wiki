### 最小コード

```cpp
#define ASLIB_INCLUDE_DL
#include "AsLib.hpp"

//メイン関数
int32_t asMain()
{
	//管理クラスの宣言
	MainControl mc(u8"SampleCode", Pos2( 960,540 ), BG_COLOR);
	return 0;
}
```