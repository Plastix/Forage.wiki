This is the development log of Forage. I'll be writing about my learning process in creating my first Android application.
 
## 1/13/16

### Use case design
I started off by implementing my API wrapper and API use case. At first I followed Fernando Cejas' interactor design. However, my API interactor needs a parameter to get nearby caches. I have to rethink my use case architecture. Class inheritance leads to class cohesion which I don't really like.

**Solution**
I decided to get rid of most of the use case inheritance. Each interactor is responsible for creating its own observable, determining what threads to subscribe on, then subscribing a subscriber. Less inheritance magic is better.

### Presenter dependency injection issues
For some reason Dagger 2 is not injecting my presenter into the fragment. 

    Process: io.github.plastix.forage, PID: 24559
    java.lang.NullPointerException: Attempt to invoke virtual method 'void io.github.plastix.forage.ui.cachelist.CacheListPresenter.getStuff()' on a null object reference at io.github.plastix.forage.ui.cachelist.CacheListFragment.onOptionsItemSelected(CacheListFragment.java:72)