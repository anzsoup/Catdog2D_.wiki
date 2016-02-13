## 개요
버튼이나 텍스트, 체력 게이지 등과 같은 화면 UI를 배치하기 위한 스크린 요소이다.

각 UI 요소들을 [[Stencil]]이라고 하고 `Canvas`는 이 `Stencil`들을 저장하고 관리한다. Canvas는 항상 가장 마지막에 그려지므로 화면의 최상단에 그려진다. [[World]]와 마찬가지로 `GameScreen`에 추가하여 사용할 수 있으며 `SetCanvas` 메소드를 이용한다.
```C#
using Microsoft.Xna.Framework;
using CatdogEngine.ScreenSystem;
using Microsoft.Xna.Framework.Graphics;
using CatdogEngine.UI;

namespace MyGame
{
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
		}
	}
}
```

## 사용
화면에 올릴 `Stencil`을 생성하고 `Canvas`에 추가하면 화면에 해당 UI가 그려진다. `Stencil`을 추가할 땐 `Add` 메소드를 사용한다.
```C#
public override void LoadContent() 
{
	base.LoadContent();

	// 캔버스 등록
	SetCanvas(canvas);

	// 버튼 추가
	Button button = new Button(this);
	canvas.Add(button);
}
```
![](https://cloud.githubusercontent.com/assets/14244903/13025682/be1630d2-d250-11e5-9204-208691a796f5.PNG)