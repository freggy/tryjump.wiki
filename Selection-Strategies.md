Selection Strategies
====================

In TryJump a selection strategy is a way to describe how units should be picked. With this feature you could configure TryJump to only pick units created in a certain time.

Writing Your Own Strategy
-------------------------

All selection strategies must extend the abstract class `UnitSelectionStrategy`. `UnitSelectionStrategy#createParkour()` will be called at the start of the game, it will therefore be called only once. The name of your custom strategy should then be put in the `SelectionStrategy` enumeration.

### Example
This example shows the default implementaion.

```JAVA
/**
 * Created by Yannic Rieger on 12.04.2018.
 *
 * <p>Strategy for randomly selecting {@link LabsSchematic}s. For random selection {@link
 * SecureRandom} is used.
 *
 * @author Yannic Rieger
 */
public class RandomSelectionStrategies extends UnitSelectionStrategy {

  public RandomSelectionStrategies(
      UnitList easy, UnitList medium, UnitList hard, UnitList extreme) {
    super(easy, medium, hard, extreme);
  }

  @Override
  public Queue<TryJumpUnit> createParkour() {
    final Queue<TryJumpUnit> parkour = new LinkedList<>();
    final Set<TryJumpUnit> easy = this.getRandomUnits(this.easy, 3);
    final Set<TryJumpUnit> medium = this.getRandomUnits(this.medium, 3);
    final Set<TryJumpUnit> hard = this.getRandomUnits(this.hard, 3);
    final Set<TryJumpUnit> extreme = this.getRandomUnits(this.extreme, 1);

    parkour.addAll(easy);
    parkour.addAll(medium);
    parkour.addAll(hard);
    parkour.addAll(extreme);

    return parkour;
  }

  private Set<TryJumpUnit> getRandomUnits(@NotNull UnitList list, int amount) {
    final SecureRandom random = new SecureRandom();
    final Set<TryJumpUnit> units = new HashSet<>();
    final List<LabsSchematic<TryjumpUnitMetadata>> schematics =
        new ArrayList<>(list.getDefaultUnits().values());

    for (int i = 0; i < amount; i++) {
      int index = random.nextInt(schematics.size());
      final LabsSchematic<TryjumpUnitMetadata> normalUnit = schematics.get(index);
      final LabsSchematic<TryjumpUnitMetadata> liteUnit =
          list.getLiteUnits().get(normalUnit.getMetadata().getName());
      schematics.remove(index);
      units.add(new TryJumpUnit(normalUnit, liteUnit));
    }
    return units;
  }
}
```