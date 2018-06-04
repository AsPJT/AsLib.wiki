# クラス
## TextureMainData

### コンストラクタ
`TextureMainData(const Tex add_id);`

使用例:`TextureMainData tmd(10);`

### 描画系
`TextureMainData& draw();`

`TextureMainData& draw(const uint8_t);`

`TextureMainData& draw(const Pos2&, const uint8_t = 255);`

`TextureMainData& draw(const Pos4&, const uint8_t = 255);`

`TextureMainData& draw(const Pos8&, const uint8_t = 255);`
