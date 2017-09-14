# Working with Populations #

The edu.uvm.banner.Population class is a convenience object for interacting with 'manual' populations in Banner.

Typical instantiation sample:

	Population pop = serviceFactory(Population,
		[application : 'AR', selection : 'SelectionName', 
		 creator : 'creator', user : 'user'])


### Properties ###

* application
* selection
* creator
* user

Parent properties.. if need to create a new population

* descr = 'Loaded via Scripttool'
* lock_ind = 'N'
* type_ind = 'S'


### Methods ###

* count() - count of the members in the population.
* removeAll() - remove all members of the poputaion.
* fetchAll() - returns a List of all members in the population.
* insertPIDM(pidm) - Inserts a new member into the population.
* doesMasterExist() - Returns Y|N. Y if the population is already defined in Banner.
* delete() - Removes the population definition from Banner.

