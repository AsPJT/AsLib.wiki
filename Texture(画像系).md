# クラス
## TextureMainData

### コンストラクタ
```cpp
TextureMainData(const Tex add_id);
```

使用例:
```cpp
TextureMainData tmd(10);
```

### 描画系
```cpp
TextureMainData& draw();
```

```cpp
TextureMainData& draw(const uint8_t);
```

```cpp
TextureMainData& draw(const Pos2&, const uint8_t = 255);
```

```cpp
TextureMainData& draw(const Pos4&, const uint8_t = 255);
```

```cpp
TextureMainData& draw(const Pos8&, const uint8_t = 255);
```
