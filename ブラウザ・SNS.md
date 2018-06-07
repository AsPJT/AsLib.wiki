test2



### `int32_t asBrowser(const char* const url_str)`
宣言
```cpp
int32_t asBrowser(const char* const url_str)
```

引数　`url_str`：URL

戻り値　`0`：成功
　`-1`：エラー発生

```cpp
#define ASLIB_INCLUDE_DL
#include "AsLib.hpp"

//メイン関数
int32_t AsMain()
{
	//管理クラスの宣言
	MainControl mc(u8"SampleCode", { 960,540 }, BG_COLOR);

	asBrowser(u8"https://github.com/");

	//メインループ
	while (asLoop()) {};
	return 0;
}
```