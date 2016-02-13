## 개요
기본 `Stencil`중 하나. 마우스 클릭으로 이벤트를 발생시킬 수 있는 버튼이다. 

## 이벤트
`Button`은 다음의 이벤트들을 갖는다.
* `ON_MOUSE_IN` : 커서가 영역 안으로 들어왔을 때
* `ON_MOUSE_OUT` : 커서가 영역 밖으로 나갔을 때
* `ON_LEFT_MOUSE_DOWN` : 커서가 영역 안에 있고 마우스 왼쪽 버튼을 눌렀을 때
* `ON_LEFT_MOUSE_UP` : `ON_LEFT_MOUSE_DOWN` 이벤트가 발생한 다음 마우스 왼쪽 버튼을 놓았을 때
* `ON_CLICK` : 버튼이 클릭됐을 때. `ON_LEFT_MOUSE_UP` 이벤트와 함께 발생한다.

각 이벤트의 타입은 다음과 같이 정의되어있다.
```C#
///////////////////////////////////////////////////////////////////////////////////////////////////////////
// 이벤트 콜백을 위한 대리자
///////////////////////////////////////////////////////////////////////////////////////////////////////////
public delegate void BUTTON__MOUSE_IN();						// ON_MOUSE_IN
public delegate void BUTTON__MOUSE_OUT();						// ON_MOUSE_OUT
public delegate void BUTTON__LEFT_MOUSE_DOWN(int x, int y);		// ON_LEFT_MOUSE_DOWN
public delegate void BUTTON__LEFT_MOUSE_UP(int x, int y);		// ON_LEFT_MOUSE_UP
public delegate void BUTTON__CLICK();							// ON_CLICK
```

버튼의 기본 목적대로 단순히 버튼을 클릭했을 때 특정 동작을 하게 하려면 `ON_CLICK`을 사용하고, 마우스의 행동에 따른 세부적인 동작을 구현하려면 `ON_LEFT_MOUSE_DOWN`과 `ON_LEFT_MOUSE_UP`을 사용하면 된다.

```C#
public class MyScreen : GameScreen 
{
	Canvas canvas;

	public MyScreen()
	{
		canvas = new Canvas();
	}

	public override void LoadContent() 
	{
		base.LoadContent();

		// 캔버스 등록
		SetCanvas(canvas);

		// 버튼 추가
		Button button = new Button(this);
		button.ON_CLICK = delegate ()
		{
			// 버튼을 클릭했을 때
		};
		canvas.Add(button);
	}
}
```

## 그래픽
### 이미지
버튼의 이미지는 평상시와 눌린상태 두 종류가 필요하다.
* `NormalImage` : 평상시 이미지
* `ClickedImage` : 마우스 왼쪽 버튼을 누른 채 있을 때 이미지

9가지의 기본 버튼 이미지를 제공한다. 버튼의 생성자에서 `ButtonType` 열거형 타입의 값을 전달하여 선택할 수 있다.
* Gray
* Red
* Yellow
* Green
* Blue
* Purple
* MintBlue
* AshBlue
* Black

```C#
// 빨간색 버튼
Button button = new Button(this, ButtonType.Red);
```

### 텍스트
텍스트는 버튼 이미지 위, 버튼 영역의 정중앙에 그려진다. `Text` 속성을 통해 변경할 수 있다.

## 영역
버튼의 영역은 `NormalImage`의 크기로 결정된다. `BufferRegion`과 `WindowRegion` 속성을 이용해 임의로 변경하는 것도 가능하다.

## 예제
다음은 버튼을 클릭하면 한 [[Behavior]]의 위치를 변경하는 예제이다.
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.UI;
using CatdogEngine.UI.StencilComponent;
using CatdogEngine.Playground;
using CatdogEngine.Playground.Object;
using CatdogEngine.Playground.Object.Component;

namespace MyGame
{
	public class MyScreen : GameScreen 
	{
		World world;
		Canvas canvas;

		public MyScreen()
		{
			world = new World();
			canvas = new Canvas();
		}

		public override void LoadContent() 
		{
			base.LoadContent();

			// 월드 등록
			SetWorld(world);

			// 캔버스 등록
			SetCanvas(canvas);

			// SpriteRenderer를 갖는 오브젝트 추가
			Behavior myObject = new EmptyObject();
			SpriteRenderer renderer = new SpriteRenderer("Gojam_Chan_00");
			myObject.AddComponent(renderer);
			myObject.Transform.Position = new Vector2(-300f, 100f);

			world.Instantiate(myObject);

			// 버튼 추가
			Button button = new Button(this);
			button.Text = "Move";
			button.ON_CLICK = delegate ()
			{
				// 클릭하면 myObject의 위치를 변경한다.
				myObject.Transform.Position = new Vector2(0f, 100f);
			};
			canvas.Add(button);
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

![](https://cloud.githubusercontent.com/assets/14244903/13028772/52319296-d2bc-11e5-93e7-bd6319579ddd.PNG)

![](https://cloud.githubusercontent.com/assets/14244903/13028773/545a7312-d2bc-11e5-9906-8d6522778456.PNG)