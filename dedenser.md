Class handles chemical point cloud downsampling.

`Dedenser` takes a user defined target percent to
 attempt downsampling of a given chemical point cloud.

Parameters
----------
**data** : *array-like of shape (N, 3)*  
Initial chemical point cloud to be downsampled.

**target** : *float, default=None*  
Target percentage for the chemical point cloud to
be downsampled to.
    
**random_seed** : *int, default=1*  
Random seed to be used by point cloud utils.    
    
**alpha** : *bool, default=False*  
Determine if alpha shapes (concave hulls) are used
to estimate cluster volumes rather than convex hulls.    

**min_size** : *int, default=15*  
The min_size parameter for HDBSCAN.    

**alpha** : *bool, default=False*   
        Determine if alphashapes (concave hulls) are used
        to estimate cluster volumes rather than convex hulls.

**epsilon** : *float, default=0.0*   
        Distance threshold for cluster merging used by HDBSCAN.

**d_weight** : *float or None, default=None*   
        Allows users to weight cluster membership targets based
        on the relative density of clusters.  High weights will
        favor the retention of members in denser clusters.

**v_weight** : *float or None, default=None*   
        Allows users to weight cluster membership targets based
        on the relative volume of clusters.  High weights will
        favor the retention of members in spatially large clusters.

**strict** : _bool, default=False_  
Determine if clusters with target points to be kept
of 0 are to be floored at 1 (`False`) or retained
as 0 (`True`).

**show** : _bool, default=False_  
When set to True, will display clusters (colored) and 
noise (black) after HDBSCAN clustering.

Attributes
----------
 
**n_target** : *int*  
Target number of points based on the percentage.

**r_target** : *int*  
Remaining number of points to select.

**keep_list** : *list*  
List of indexes to keep after downsampling.

**state** : *str*  
The current state of downsampling: 'thinner' or 'noisy'.

**clusters** : *numpy.ndarray*  
Array of cluster labels after clustering.

**vol** : *float*  
The volume of the convex hull of all clusters.

Methods
-------
**start**( )  
Performs clustering and calculates cluster volumes.

**check_state**( )  
Checks the state of the downsampling process.

Downsamples the entire chemical cloud if HDBSCAN selected too much noise
or continues with the dedensing algorithm otherwise.

**thinner**( )  
Performs downsampling when the target percentage is not achieved.

Calculates the number of points to be removed per cluster based on their volumes.  
Performs downsampling using Poisson disk sampling for larger clusters.

**manage_targets**(*c_is, c_pointses*)  
Checks for clusters with fewer points than their target value.  

Updates the remaining targets and clusters by keeping all points from clusters with fewer points than their target and removing them from the running list of clusters.

**choice**(*indexs, targ*)  
Randomly selects indexes from a given list.

**downsample**( )  
The main method that initiates and runs the downsampling process.

Calls the **`start()`** method to perform clustering and calculate cluster volumes
and then checks the state of the downsampling process with **`check_state()`**.  

If the state is `'noisy'`, the noise from HDBSCAN is downsampled based on its volume
prior to the downsampling of clusters using the **`thinner()`** method.  

If the state is `'thinner'`, performs downsampling using the **`thinner()`** method.  

After **`thinner()`** is run, it returns the list of point cloud indexes to be kept.  

Returns
-------
**keep_list** : *numpy.ndarray*  
List of indexes to be kept after downsampling.