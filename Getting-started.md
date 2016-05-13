Getting started is easy. In fact, RedStar.Amounts doesn't require any setting up, although you probably want to work with the standard units. In that case, all you need is one line of code, before you start using Amounts:

    UnitManager.RegisterByAssembly(typeof(LengthUnits).Assembly);

This registers all units in the RedStar.Amounts.StandardUnits assembly. These will be the units you most likely want to work with. You can find [an overview in the code](https://github.com/petermorlion/RedStar.Amounts/tree/master/RedStar.Amounts.StandardUnits).

After the UnitManager knows all the units to use, you can start working with amounts:

    var myWeight = new Amount(70, MassUnits.KiloGram);
    var myWeightOnTheMoon = myWeight * 0.65;
    Console.WriteLine(myWeightOnTheMoon); // 45.5 Kg
    Console.WriteLine(myWeightOnTheMoon == new Amount(45.5, MassUnits.KiloGram)); // True

Read more on using [composite units](Composite-units) or [registering your own units](Registering-your-own-units).