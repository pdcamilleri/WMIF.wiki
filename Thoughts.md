Check user has JS enabled.

Check user has decent browser (i.e. no old IE)

Set of 3 choices possible, not just 2.

design of the game + all pages?

***

Need to be able to have one or all of the information formats presented at the same time. So perhaps just grab the outcomes from the data file, then have a function `displayProduct()` which takes the outcomes and knows what formats needs to be created, and not only creates the new formats (by transforming the original data) but puts them on the page. Something like


    function displayProduct(list outcomes, set formats) {

        if (formats.contains(distribution)) {
            dist = createDistribution(outcomes); // used the outcomes to generate html for distribution
            displayDistribution(dist); // inserts html into distribution tags on the page
        }
        ... same for other formats?
}

Or go the other way and generalise it somehow to be associated with the distribution? So build a product object that contains the distributions (and images or something in future) 

    product.drawDistribution();

which will transform the data and draw the distribution in the correct spot?


***


http://d3js.org/

http://www.highcharts.com/demo