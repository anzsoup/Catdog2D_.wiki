## 개요
모든 `World`가 하나씩 가지고 있는 `Behavior`이다. Graphics적인 의미의 그 Camera는 아니고 `World`에서 카메라의 효과를 내기 위해 만들어 놓은 것이다.

각 `Behavior`는 `Camera`와의 상대적 위치에 따라 화면에 그려지는 위치가 달라진다.

## 특징
`Camera`는 `Behavior`지만 다른 `Behavior`와 구분된 몇가지 특징을 가진다.
* `Transform.Rotation`을 사용하지 않는다. 값이 변해도 의미가 없다.
* `Camera`에 추가된 `BehaviorComponent`들은 작동하지 않는다.
* 한 `World`에 동시에 여러개 존재할 수 없다.

## 사용
`Behavior`이므로 `Start`와 `Update` 로직을 갖는다. 카메라가 능동적으로 행동하게 하고싶다면 `Camera`를 상속하는 새로운 클래스를 만들어서 `World`에 넘겨주면 된다. 카메라를 넘겨줄 땐 `SetCamera` 메소드를 사용한다.
```C#
World world = new World();

Camera myCamera = new MyCamera();

world.SetCamera(myCamera);
```

### 줌
`World`상에 보이는 모든 `Behavior`들은 `Camera`의 `Zoom` 값만큼 확대되거나 축소되어 보인다.
```C#
// 2배 확대
world.Camera.Zoom = 2f;
```