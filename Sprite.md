## 개요
`Texture2D`를 래핑한 클래스. 여러가지 상태 정보를 포함한다.
### 그리기
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.Graphics;

namespace MyGame
{
	public class MyScreen : GameScreen 
	{
		Sprite sprite;

		public override void LoadContent() 
		{
			base.LoadContent();

			// "Gojam_Chan_01"이라는 이름을 가진 이미지로 스프라이트 생성
			sprite = new Sprite(Content.Load<Texture2D>("Gojam_Chan_01"));
		}

		public override void Draw(SpriteBatch spriteBatch, GameTime gameTime) 
		{
			// 스프라이트 그리기
			if(sprite != null) sprite.Draw(spriteBatch);
		}
	}
}
```
![](https://cloud.githubusercontent.com/assets/14244903/13003073/aeaaa2a8-d1b6-11e5-9e8d-236fef64120f.PNG)
`Sprite`는 위치, 스케일, 회전각 등의 속성을 이용해 조작할 수 있다. 위치는 좌측상단이 기준이다.
```C#
// 위치를 바꾸고 가로 0.5배, 세로 0.5배로 축소한다.
sprite.Position = new Vector2(100f, 100f);
sprite.Scale = new Vector2(0.5f, 0.5f);
```
회전은 호도법을 사용하며 텍스쳐의 정중앙을 중심으로 회전한다.
```C#
// 45도만큼 회전한다.
sprite.Rotation = (float)(Math.PI / 4);
```
![](https://cloud.githubusercontent.com/assets/14244903/13003329/6287a414-d1b8-11e5-8c24-8214b05078cb.PNG)

### 기타 속성
`Sprite`의 크기를 나타내는 속성은 두가지가 있다.
* Width, Height : `Sprite`의 실제 크기. 텍스쳐의 크기와 스케일값에 의해 결정된다.
* TextureWidth, TextureHeight : 스케일과는 무관한 실제 텍스쳐 파일의 크기.