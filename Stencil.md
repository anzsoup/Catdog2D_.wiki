## 개요
[[Canvas]]에 그리는 각 UI 요소들을 `Stencil`이라고 한다. 버튼, 텍스트, 게이지, 팝업 등이 `Stencil`의 예가 될 수 있다. Catdog Engine에는 몇가지 기본 `Stencil`이 구현되어 있으므로 그대로 사용하거나 새로운 `Stencil`을 만들 때 상속하여 이용할 수 있다.

### 속성
#### Position
버퍼상에서의 `Stencil`의 위치를 나타낸다. `Vector2`

#### BufferRegion
버퍼상에서 차지하는 영역을 나타낸다. `Position`이 나타내는 위치가 좌측상단이 되도록 자동으로 갱신된다. `RectAngle`

#### WindowRegion
실제로 윈도우 화면에서 차지하는 영역을 나타낸다. 입력처리를 할 때 사용되는 값이다. 윈도우 크기가 변하면 `Stencil`이 차지하는 영역도 변해야 하기 때문에 필요하다. `RectAngle`

## 사용
`Update`와 `Draw` 로직을 갖는다. 또한 `InputListener`를 상속하므로 입력처리를 위해 여러 콜백 메소드들을 사용할 수 있다.
```C#
using CatdogEngine.UI.StencilComponent;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;
using CatdogEngine.ScreenSystem;

namespace MyGame
{
	public class MyStencil : Stencil
	{
		public MyStencil(GameScreen currentScreen) : base(currentScreen)
		{

		}

		public override void Update(GameTime gameTime)
		{

		}

		public override void Draw(SpriteBatch spriteBatch, GameTime gameTime)
		{
			
		}

		public override void OnKeyDown(Keys key)
		{
			
		}

		public override void OnKeyUp(Keys key)
		{
			
		}

		public override void OnLeftMouseDown(int x, int y)
		{
			
		}

		public override void OnLeftMouseUp(int x, int y)
		{
			
		}

		public override void OnMouseMove(int x, int y)
		{
			
		}
	}
}
```