Getting started is easy. Install via Nuget:

    Install-Package RedStar.Amounts

This will install the package with the basic classes. The most important of those are [`Amount`](https://github.com/petermorlion/RedStar.Amounts/blob/master/RedStar.Amounts/Amount.cs) and [`Unit`](https://github.com/petermorlion/RedStar.Amounts/blob/master/RedStar.Amounts/Unit.cs).

In fact, RedStar.Amounts doesn't require anything else, although you probably want to work with the standard units. In that case, install the RedStar.Amounts.StandardUnits package:

    https://www.nuget.org/packages/RedStar.Amounts.StandardUnits/

Then, all you need is one line of code, before you start using Amounts:

    UnitManager.RegisterByAssembly(typeof(LengthUnits).Assembly);

Usually, you would do this on startup of your application. This registers all units in the RedStar.Amounts.StandardUnits assembly. These will be the units you most likely want to work with. You can find [an overview in the code](https://github.com/petermorlion/RedStar.Amounts/tree/master/RedStar.Amounts.StandardUnits).

After the UnitManager knows all the units to use, you can start working with amounts. Read more on [the basics](The-basics).