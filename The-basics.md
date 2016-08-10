Working with Amounts is easy and should be self explanatory:

    var myWeight = new Amount(70, MassUnits.KiloGram);
    var myWeightOnTheMoon = myWeight * 0.65;
    Console.WriteLine(myWeightOnTheMoon); // 45.5 Kg
    Console.WriteLine(myWeightOnTheMoon == new Amount(45.5, MassUnits.KiloGram)); // True

Read more on using [composite units](Composite-units) or [registering your own units](Registering-your-own-units).