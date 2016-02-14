## 개요
`Behavior`는 하위요소들을 포함하여 다양한 기능을 추가할 수 있다. 그 하위요소들을 `BehaviorComponent`라고 하며 [Unity3D](https://unity3d.com/kr)의 Component와 비슷하다.

## 사용법
`Behavior`의 **생성자에서** `AddComponent`메소드를 사용하여 추가한다.
```C#
public class MyObject : Behavior
{
	public MyObject()
	{
		// SpriteRendere 컴포넌트를 추가
		SpriteRenderer renderer = new SpriteRenderer("fileName");
		AddComponent(renderer);
	}

	public override void Start()
	{
			
	}

	public override void Update(GameTime gameTime)
	{
			
	}
}
```

## Custom BehaviorComponent
`BehaviorComponent`를 상속하여 직접 컴포넌트를 제작할 수 있다.
```C#
using CatdogEngine.Playground.Object.Component;
using CatdogEngine.Playground;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace MyGame
{
	public class MyComponent : BehaviorComponent
	{
		public override void Initialize(World world)
		{
			
		}

		public override void Update(GameTime gameTime)
		{
			
		}

		public override void Draw(SpriteBatch spriteBatch, GameTime gameTime)
		{
			
		}
	}
}
```
#### public abstract void Initialize(World world)
`Behavior`가 Instantiate 되는 시점에 호출된다. 필요한 정보를 `world`로부터 받아서 초기화 작업을 수행하면 된다.

#### public abstract void Update(GameTime gameTime)
Update 로직

#### public abstract void Draw(Spritebatch spriteBatch, GameTime gameTime)
Draw 로직

#### Owner
해당 컴포넌트를 소유하고 있는 `Behavior`를 참조할 때에는 `Owner` 속성을 이용한다.

## GetComponent<T>()
`Behavior`의 `GetComponent<T>()`메소드를 사용하면 해당 타입의 컴포넌트를 검색할 수 있다.

* `GetComponent<T>()` : 가장먼저 검색된 컴포넌트 하나를 반환한다. 검색된 컴포넌트가 없으면 null을 반환한다.
* `GetComponents<T>()` : 모든 컴포넌트를 검색해서 `List<BehaviorComponent>` 형태로 반환한다. 검색된 컴포넌트가 없으면 null을 반환한다.