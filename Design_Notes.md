# Design Notes

## SPI domain objects :

In the context of DDD, when an entity (aggregate or model) or service require to interact with external functionality the use of SPI is required.
Until now in the project I worked on SPI was used mainly to interact with external services (external APIs).
In those cases the SPI was injected through constructors and the instances are brought by an implementation of the SPI by using @Service spring annotation.

Example :
> AssuranceSPI <- AssuranceWebAdapter  
> Entity -> AssuranceSPI

Let's say that there is another functionality, CalculateEligibility. As it doesn't require external access, the Entity can call the class directly.

```java
interface CalculateEligibilityData {
  Data getData();
}

class Entity implements CalculateEligibilityData {
  Data getData() {
    ...
  }
}

class CalculateEligibility {
  public static Resultat calculate(CalculateEligibilityData data) {
    ...
  }
}
```

> Entity -> CalculateEligibility  
> CalculateEligibility.calculer(entity)

But what happens if CalculateEligibility turns into an interface and the implementations depend on the sub-class of the entity.
Entity sub-classes (EntityA, EntityB), CalculateEligibilityImplA, CalculateEligibilityImplB

```java
interface CalculateEligibility {
  Resultat calculate(CalculateEligibilityData data) {
    ...
  }
}
```

Two options are available:

1. Use polymorphism

```java
abstract class Entity implements CalculateEligibilityData {
  ...
  public Entity(...) {
    ...
  }
  ...
  protected abstract CalculateEligibility calculateurEligibilite();
}

class EntityA extends Entity {
  ...
  private static final CalculateEligibility CALC = new CalculateEligibilityImplA();
  ...
  public EntityA() {
    ...
  }
  ...
  protected CalculateEligibility calculateurEligibilite() {
    return CALC; 
  }
}

class EntityB extends Entity {
  ...
  private static final CalculateEligibility CALC = new CalculateEligibilityImplB();
  ...
  public EntityB() {
    ...
  }
  ...
  protected CalculateEligibility calculateurEligibilite() {
    return CALC; 
  }
}
```

2. By constructor injection

```java
abstract class Entity implements CalculateEligibilityData {
  ...
  private final CalculateEligibility calc;
  public Entity(..., CalculateEligibility calc,...) {
    this.calc = calc;
  }
}

class EntityA extends Entity {
  ...
  public EntityA(...) {
    super(..., new CalculateEligibilityImplA(), ...)
  }
}

class EntityB extends Entity {
  ...
  public EntityB(...) {
    super(..., new CalculateEligibilityImplB(), ...)
  }
}

```
