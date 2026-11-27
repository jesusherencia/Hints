# Design Notes

## SPI domain objects :

In the context of DDD, when an entity (aggregate or model) or service require to interact with external functionality the use of SPI is required.
Until now in the project I worked on SPI was used mainly to interact with external services (external APIs).
In those cases the SPI was injected through constructors and the instances are brought by an implementation of the SPI by using @Service spring annotation.

Example :
> AssuranceSPI <- AssuranceWebAdapter  
> Entity -> AssuranceSPI

```java
package domain;
interface AssuranceSPI {
  Assurance obtain(...);
}

package infrastructure;
class AssuranceWebAdapter implements AssuranceSPI {
  Assurance obtain() {
    ...
  }
}

package domain;
class Entity {
  private AssuranceSPI assurance;
  public Entity(..., AssuranceSPI assurance,...) {
    this.assurance = assurance;
  }
}
```

### Special Case
Let's say that there is another functionality, CalculateEligibility. As it doesn't require external access, the Entity can call the class directly.

```java
package domain;
interface CalculateEligibilityData {
  Data getData();
}

package domain;
class Entity implements CalculateEligibilityData {
  Data getData() {
    ...
  }
}

package domain;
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
package domain;
interface CalculateEligibility {
  Resultat calculate(CalculateEligibilityData data) {
    ...
  }
}
```

Two options are available:

1. Use polymorphism

```java
package domain;
abstract class Entity implements CalculateEligibilityData {
  ...
  public Entity(...) {
    ...
  }
  ...
  protected abstract CalculateEligibility calculateurEligibilite();
}

package domain;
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

package domain;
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
package domain;
abstract class Entity implements CalculateEligibilityData {
  ...
  private final CalculateEligibility calc;
  public Entity(..., CalculateEligibility calc,...) {
    this.calc = calc;
  }
}

package domain;
class EntityA extends Entity {
  ...
  public EntityA(...) {
    super(..., new CalculateEligibilityImplA(), ...)
  }
}

package domain;
class EntityB extends Entity {
  ...
  public EntityB(...) {
    super(..., new CalculateEligibilityImplB(), ...)
  }
}

```
