## 개요
`World` 내에서 독립적으로 행동하는 Game Object. [Unity3D](https://unity3d.com/kr)의 MonoBehavior와 비슷하다. Start와 Update로직을 갖고 있으며 [Unity3D](https://unity3d.com/kr)의 Start, Update와 용도가 같다.
```C#
using CatdogEngine.Playground.Object;
using Microsoft.Xna.Framework;

namespace MyGame
{
	public class MyObject : Behavior
	{
		public override void Start()
		{
			// Instantiate 된 직후 호출된다.
		}

		public override void Update(GameTime gameTime)
		{
			// 매 프레임마다(World의 Update로직에서) 호출된다.
		}
	}
}
```
### Start
Behavior가 Instantiate된 직후에 한번 호출되는 메소드. Behavior가 생성되고 처음 수행해야할 일을 이곳에서 프로그래밍한다. [Unity3D](https://unity3d.com/kr)에서는 MonoBehavior의 생성자를 개발자가 손댈 수 없고 엔진이 관리하지만 Catdog Engine에서는 생성자에서 처리해야할 일을 이곳에서 처리하지 않는 것을 권장한다. 즉 생성자가 필요할 땐 생성자를 사용할 것. 대표적으로는 [[BehaviorComponent]]를 추가하는 작업이 있다. BehaviorComponent에 대해서는 해당 문서에서 설명.

### Update
Behavior의 주요 동작을 여기서 프로그래밍한다. Behavior가 World로부터 소멸될 때까지 매 프레임마다 반복적으로 호출된다.

## 입력처리
`Behavior`클래스는 `InputListener`인터페이스를 상속하고있다. 마우스나 키보드 입력처리가 필요할 땐 관련 메소드를 재정의하기만 하면 된다.
```C#
public override void OnKeyDown(Keys key)
{
	// 키보드 키를 눌렀을 때
	// key : 현재 누른 키
}

public override void OnKeyUp(Keys key)
{
	// 키보드 키를 놓았을 때
	// key : 방금 누르고 있었던 키
}

public override void OnLeftMouseDown(int x, int y)
{
	// 마우스 왼쪽버튼을 눌렀을 때
	// x, y : 현재 커서 좌표
}

public override void OnLeftMouseUp(int x, int y)
{
	// 마우스 왼쪽버튼을 놓았을 때
	// x, y : 현재 커서 좌표
}

public override void OnMouseMove(int x, int y)
{
	// 마우스를 움직였을 때
	// x, y : 현재 커서 좌표
}
```

### HasSeparateInputProcess
`Behavior`의 각 입력 콜백들은 `GameScreen`이 호출하고, `ScreenManager`의 관리를 받는다. `Instantiate`될 때 `InputManager`에 해당 `Behavior` 등록되고 `Destroy`될 때 해제된다. 이러한 관리의 대상에서 벗어나서 직접 프로그래밍 하고 싶을 때,`HasSeparateInputProcess`의 값을 `true`로 해 준다. `InputListener`의 등록과 해제를 확실히 하여 의도하지 않은 동작이 발생하지 않도록 주의해야한다.

## 트리거
[[Location]]이라는 [[BehaviorComponent]]를 갖고있으면 트리거를 이용할 수 있다. 다른 `Location`이 자신의 `Location`과 충돌하면 트리거 이벤트가 발생하고, `OnTriggerEnter`와 `OnTriggerExit`메소드를 재정의하여 그 트리거 이벤트를 사용할 수 있다.
```C#
public override void OnTriggerEnter(Location mine, Location other)
{
	// 다른 Location이 내 Location 영역으로 들어왔을 때
	// mine : 내 Location, other : 상대방의 Location
}

public override void OnTriggerExit(Location mine, Location other)
{
	// 내 Location 영역에 있던 Location이 빠져나갔을 때
	// mine : 내 Location, other : 상대방의 Location
}
```

## Destroy()
자기 자신을 `World`에서 제거한다. `World.Destroy(this)`와 동일하다.

## EmptyObject
새로운 클래스로 만들어 놓을정도로 자주 사용하는 `Behavior`가 아닐경우 `EmptyObject` 인스턴스를 생성해 무명의 `Behavior`를 만들 수 있다. Start나 Update따위의 메소드는 delegate를 전달해 주는방식으로 정의한다.
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.Playground;
using CatdogEngine.Playground.Object;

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
			SetWorld(world);

			// 빈 오브젝트 생성
			EmptyObject emptyObject = new EmptyObject();

			emptyObject.START = delegate ()
			{
				// Start 메소드
			};

			emptyObject.UPDATE = delegate (GameTime gameTime)
			{
				// Update 메소드
			};

			// 정의한 오브젝트를 Instantiate
			world.Instantiate(emptyObject);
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

## 예제
다음은 화면 오른쪽 끝에서 왼쪽으로 일정한 속력으로 이동하는 `Behavior`를 구현한 코드이다.
#### GojamChan.cs
```C#
using CatdogEngine.Playground.Object;
using CatdogEngine.Playground.Object.Component;
using Microsoft.Xna.Framework;

namespace MyGame
{
	public class GojamChan : Behavior
	{
		public GojamChan()
		{
			// 이미지를 붙이기 위한 SpriteRenderer
			SpriteRenderer renderer = new SpriteRenderer("Gojam_Chan_00");
			AddComponent(renderer);

			// 스케일
			Transform.Scale = new Vector2(0.5f, 0.5f);
		}

		public override void Start()
		{
			Transform.Velocity = new Vector2(-20f, 0f);
		}

		public override void Update(GameTime gameTime)
		{
			
		}
	}
}
```

#### MyScreen.cs
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.Playground;
using CatdogEngine.Playground.Object;

namespace MyGame
{
	public class MyScreen : GameScreen 
	{
		World world;

		public MyScreen()
		{
			// 월드 등록
			world = new World();
			SetWorld(world);
		}

		public override void LoadContent() 
		{
			base.LoadContent();

			// GojamChan을 생성하고 월드에 추가
			Behavior gojamchan = new GojamChan();
			gojamchan.Transform.Position = new Vector2(400f, 0f);
			world.Instantiate(gojamchan);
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
![](https://cloud.githubusercontent.com/assets/14244903/13005761/68d67ed0-d1c7-11e5-8c9a-fb646d786546.PNG)