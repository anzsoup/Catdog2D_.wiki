## 개요
`World`는 [Unity3D](https://unity3d.com/kr)의 스크립팅 방식을 흉내낸 다음과 같은 특징을 갖는 시스템이다.
* 개별적으로 동작하는 `Behavior`들을 [Unity3D](https://unity3d.com/kr)에서 프로그래밍 하듯이 제작하여 사용할 수 있다.
* 윈도우 좌표와 구분된 새로운 좌표계를 가진다. 이 좌표계는 윈도우 좌표와 반대로 윗방향이 y축의 양의 방향이다.
* 카메라를 하나 가지고 있어서 필요할 경우 카메라 기능을 이용한 화면 효과를 만들 수 있다.

## 사용법
`World` 인스턴스를 생성해 `GameScreen`에 추가하면 된다.
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.Playground;

namespace MyGame
{
	public class MyScreen : GameScreen 
	{
		World world;

		public MyScreen()
		{
			// World 인스턴스 생성
			world = new World(this);
		}

		public override void LoadContent() 
		{
			base.LoadContent();

			// 스크린에 World를 등록한다.
			this.World = world;
		}

		public override void Update(GameTime gameTime) 
		{
			base.Update(gameTime);
		}

		public override void Draw(SpriteBatch spriteBatch, GameTime gameTime) 
		{
			
		}
	}
}
```