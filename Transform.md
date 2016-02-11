## 개요
`Transform`은 `World` 안에서 `Behavior`의 상태를 나타내는 정보들을 담고있는 클래스이다. 모든 `Behavior`는 `Transform` 인스턴스를 하나씩 갖는다.
* Position : 위치 `Vector2`
* Velocity : 속도 `Vector2`
* Rotation : 회전각 `float`
* Scale : 스케일 `Vector2`

## Local 좌표계
`Behavior`는 `World`좌표계에 존재하면서 자신의 Local 좌표계를 갖는다. `Up`과 `Right` 속성을 이용하여 Local 좌표계의 좌표축을 변경할 수 있다.

### Up
Y좌표축의 양의 방향

### Right
X좌표축의 양의 방향
```C#
Transform.Velocity = new Vector2(0f, 10f);
Transform.Up = new Vector2(1f, 0f);
```
이 `Behavior`는 Local 좌표계의 X축이 오른쪽, Y축이 아래를 향하고, 실제 `World`좌표계에서 갖는 속도는 (10f, 0f)가 된다.