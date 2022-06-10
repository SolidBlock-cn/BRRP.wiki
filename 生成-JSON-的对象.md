本模组是 ARRP 的分支，因此可以使用 ARRP 中的一些 JSON 对象。BRRP 也提供了一些新的，同时将部分旧的对象标记为 `@Deprecated`。

在本模组中，大多数类都实现了 `JSONSerializable` 接口，以决定这些对象如何生成 JSON。你也可以覆盖此方法来手动指定需要生成的 JSON。此外，部分类提供了静态方法 `delegate` 并传入一个 Minecraft 原版的可生成 JSON 的对象。

本文依次讲解这些对象。

## 方块状态

方块状态是对方块在不同方块状态下使用的模型的定义。该文件指定了这个方块在拥有特定的方块状态属性时应该使用哪个模型。

方块状态分类两种：`variants` 和 `multipart`。`variants` 表示每个可能的属性组合下都对应一个模型，而 `multipart` 则由多个部分组成，每个部分都有一个可选的条件，方块模型符合该条件时，渲染时就会使用该模型。

本模组使用 JBlockStates 类来代表方块状态。可以使用静态方法 `JBlockStates.ofVariants` 和 `JBlockStates.ofMultiparts` 来创建对应类型的对象。`JBlockStates.simple` 可以创建一个最简单的方块状态，在任何情况下都使用一个单一的方块模型。`JBlockStates.simpleRandomRotation` 可以创建一个具有随机旋转的方块模型，同样也不考虑其方块状态。`JBlockStates.simpleHorizontalFacing` 生成的模型会根据其 `facing` 属性来决定模型朝向，`JBlockStates.simpleSlab` 可以创建一个基本的台阶方块状态。

ARRP 模组的 `JState` 已不建议使用，但是可以通过 `JBlockStates.of` 方法来将其“转化”为 BRRP 中的 JBlockStates 对象。此外，可以使用 `JBlockStates.delegate` 以使用 Minecraft 原版的 BlockStateSupplier 对象，而原版的 BlockStateModelGenerator 提供了很多用于生成对象的静态方法（均已通过 access widener 设为 public）。例如，`JBlockStates.delegate(BlockStateModelGenerator.createStairsBlockState(...))` 可直接生成一个表示楼梯的方块状态对象。