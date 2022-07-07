Finding clusters in 2D data points.  This project demonstrate how to use the KMeans class in your code.

The output looks like this

![image](https://user-images.githubusercontent.com/2046227/177820920-0a3c2887-bc86-4f74-b846-23e2720918c4.png)

Here is the essential code

```C++
void cSolution::findClusters()
{
    // Construct the KMeans class
    KMeans KM;

    // loop over data
    for (auto &l : myData)
    {
        // construct data point
        cDataPoint dp(2);
        dp.d[0] = l.x;
        dp.d[1] = l.y;

        // add data point to KMeans
        KM.Add(dp);
    }

    // Initialize KMeans with required number of clusters
    KM.Init(4, false);

    // run KMeans algorithm to find clusters
    KM.Iter( 10 );

    // store cluster centers
    for (auto &c : KM.clusters())
    {
        cLoc l;
        l.x = c.center().d[0];
        l.y = c.center().d[1];
        myClusterCenter.push_back(l);
    }
}
```

The compete code for the application is in `src/xyCluster.cpp`