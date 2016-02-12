## 개요
문자열을 한 줄로 출력할 수 있는 그래픽 요소이다.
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
		SpriteText spriteText;

		public override void LoadContent() 
		{
			base.LoadContent();

			// "Font"라는 스프라이트 폰트로 된 SpriteText 생성
			spriteText = new SpriteText(Content.Load<SpriteFont>("Font"));
			spriteText.Text = "Korea University";
		}

		public override void Draw(SpriteBatch spriteBatch, GameTime gameTime) 
		{
			// SpriteText 그리기
			if (spriteText != null) spriteText.Draw(spriteBatch);
		}
	}
}
```
![](https://cloud.githubusercontent.com/assets/14244903/13004034/50a05026-d1bc-11e5-967f-bd3a5d50ffb3.PNG)

`SpriteFont`와 XNA가 문자를 출력하는 방식에 대한 자세한 설명은 이 문서에서 하지 않는다.