## 개요
`Behavior`에 `Sprite`를 붙일 수 있는 컴포넌트이다.

## 사용
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.Playground;
using CatdogEngine.Playground.Object;
using CatdogEngine.Playground.Object.Component;

namespace MyGame
{
	public class MyScreen : GameScreen 
	{
		World world;

		public MyScreen()
		{
			world = new World();
		}

		public override void LoadContent() 
		{
			base.LoadContent();

			// 월드 등록
			SetWorld(world);

			EmptyObject empty = new EmptyObject();

			// "Gojam_Chan_02"라는 이미지를 갖는 SpriteRenderer
			SpriteRenderer renderer = new SpriteRenderer("Gojam_Chan_02");

			// SpriteRenderer를 Behavior에 추가
			empty.AddComponent(renderer);

			world.Instantiate(empty);
		}
	}
}
```

`SpriteRenderer`뿐만 아니라 모든 컴포넌트는 `Behavior`의 `Transform`에 종속적이다.
```C#
// Behavior의 스케일을 절반으로 축소하면 스프라이트의 크기도 축소된다.
empty.Transform.Scale = new Vector2(0.5f, 0.5f);
```
![](https://cloud.githubusercontent.com/assets/14244903/13005444/67e345a0-d1c5-11e5-9e33-6bcc1c4d3e32.PNG)