```csharp
using System;

public class BreadRecipe 
{ 
    // Ingredients as properties 
    public double LukewarmWater { get; set; } // in grams 
    public double VegetableOil { get; set; } = 50; // in grams 
    public double HoneyOrSubstitute { get; set; } // in grams, honey, molasses, or maple syrup 
    public double WholeWheatFlour { get; set; } = 397; // in grams 
    public double InstantYeast { get; set; } = 2.5; // in teaspoons 
    public double DryMilk { get; set; } = 28; // in grams 
    public double TableSalt { get; set; } = 8; // in grams

    public BreadRecipe(double water, double sweetener)
    {
        LukewarmWater = water;
        HoneyOrSubstitute = sweetener;
    }

    public void PrepareDough()
    {
        Console.WriteLine("Weigh your flour or measure it by gently spooning it into a cup, then sweeping off any excess.");

        Console.WriteLine("In a large bowl or the bowl of your stand mixer, combine all of the ingredients.");
        Console.WriteLine("Stir just until the dough starts to leave the sides of the bowl.");
        Console.WriteLine("Let it rest for 20 to 30 minutes; this gives the flour a chance to absorb some of the liquid and the bran to soften, making the dough easier to knead.");
    }

    public void KneadDough(bool byHand)
    {
        if (byHand)
        {
            Console.WriteLine("Transfer the dough to a lightly greased surface, oil your hands, and knead it for 6 to 8 minutes, or until it's smooth and supple.");
        }
        else
        {
            Console.WriteLine("If kneading in a stand mixer, attach the dough hook and knead for 5 to 7 minutes at low speed, until the dough is soft and smooth.");
        }

        Console.WriteLine("Adjust its consistency with additional flour or water, if necessary.");
    }

    public void LetItRise()
    {
        Console.WriteLine("Transfer the dough to a lightly greased bowl, cover it, and let it rise until puffy though not necessarily doubled in bulk, 1 to 2 hours.");
    }
}

class Program 
{ 
    static void Main(string[] args) 
    { 
        BreadRecipe myBread = new BreadRecipe(241, 85); // Adjust values based on the specific recipe needs.

        myBread.PrepareDough();
        myBread.KneadDough(byHand: true);
        myBread.LetItRise();

        Console.WriteLine("Bread is ready to be baked.");
    }
}
