## 개요
`Location`을 추가하면 해당 `Behavior`는 Trigger 이벤트를 이용할 수 있다. `Location`은 `Width`와 `Height`를 갖는 직사각형 영역이며 다른 `Location`과 충돌할 수 있다.
```C#
// width = 64, height = 32 크기를 갖는 Location
Location location = new Location(64f, 32f);
AddComponent(location);
```

### 위치
위치를 나타내는 속성은 두 가지가 있다.
* RelativePosition : `Owner`에 대한 상대적 위치. `Vector2`
* WorldPosition : `World` 상에서의 실제 위치. `Vector2`

주의할 점은 `WorldPosition`을 이용해 `Location`의 위치를 설정해도 `Owner`의 위치가 변하면 그에 따라 `Location`도 함께 이동한다는 점이다.

### Trigger
`Behavior`가 `Location` 컴포넌트를 가지면 `OnTriggerEnter`와 `OnTriggerExit` 이벤트가 발생하고, 사용할 수 있다. `Behavior`에서 아래의 두 메소드를 재정의하여 사용한다.

#### OnTriggerEnter
```C#
public override void OnTriggerEnter(Location mine, Location other)
{

}
```
다른 `Behavior`의 `Location`이 해당 `Behavior`의 `Location` 영역 안으로 들어올 때 발생한다. `mine`은 자신의 Location, `other`은 상대방 Location이다.

#### OnTriggerExit
```C#
public override void OnTriggerExit(Location mine, Location, other)
{

}
```
영역 안으로 들어왔던 `Location`이 빠져나갈 때 발생한다.

### Label
여러 `Location`들을 분류할 필요가 있을 때 사용할 수 있는 `string` 속성이다.
```C#
public override void OnTriggerEnter(Location mine, Location other)
{
	// 적과 충돌했을 때 데미지를 입는다.
	if(other.Lable.Equals("Enemy"))
	{
		GetDamaged();
	}
}
```

### Location이 직접 이벤트 처리
`ON_TRIGGER_ENTER`와 `ON_TRIGGER_EXIT` 속성을 이용하여 Location이 직접 이벤트를 처리하게 할 수 있다.
```C#
Location location = new Location(100f, 100f);

// OnTriggerEnter 이벤트
location.ON_TRIGGER_ENTER = delegate (Location other)
{

};

// OnTriggerExit 이벤트
location.ON_TRIGGER_EXIT = delegate (Location other)
{

};

AddComponent(location);
```

이 방식은 하나의 `Behavior`에 여러 `Location`을 추가해서 사용할 때 유용하다.