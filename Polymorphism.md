# Polymorphism

JVM は定義した型のメソッドではなく、変数で参照しているオブジェクトの適切なメソッドを呼び出す。このことを`仮想メソッド呼び出し（virtual method invocation）`と呼ぶ。

例）

```java

public class Bicycle {

  int cadence = 0;
  int speed = 0;
  int gear = 1

  // ...

  public void printDescription() {
    System.out.println("\nBike is " + "in gear" + this.gear + " with cadence of " + this.cadence + " and travelling at a speed of " + this.speed + ". ");
  }
}

public class MountainBike extends Bicycle {

  private String suspension;

  public MountainBike(
      int startCadence,
      int startSpeed,
      int startGear,
      String suspensionType) {

    super(startCadence, startSpeed, startGear);
    this.setSuspension(suspensionType);
  }

  // ...

  public void printDescription() {
    super.printDescription();
    System.out.println("The " + "MountainBike has a " + getSuspension() + " suspension.");
  }
}

public class RoadBike extends Bicycle {

  // ミリメートル（mm）で
  private int tireWidth;

  public RoadBike(
      int startCadence,
      int startSpeed,
      int startGear,
      int newTireWidth) {

    super(startCadence, startSpeed, startGear);
    this.setTireWidth(tireWidth);
  }

  // ...

  public void printDescription() {
    super.printDescription();
    System.out.println("The RoadBike has a " + getTireWidth() + " MM tires.");
  }
}

public class TestBikes {

  public static void main(String[] args) {
    Bicycle bike01, bike02, bike03;

    bike01 = new Bicycle(20, 10, 1);
    bike02 = new MountainBike(20, 10, 5, "Dual");
    bike03 = new RoadBike(40, 20, 8, 23);

    bike01.printDescription(); // → Bike is in gear 1 with a cadence of 20 and travelling at a speed of 10.
    bike02.printDescription();
    // → Bike is in gear 5 with a cadence of 20 and travelling at a speed of 10.
    //   The MountainBike has a Dual suspension.
    bike03.printDescription();
    // → Bike is in gear 8 with a cadence of 40 and travelling at a speed of 20.
    //   The RoadBike has 23 MM tires.
  }
}
```
