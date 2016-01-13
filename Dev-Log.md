Note challenges when they arise. 

## 1/13/16
Implementing my API wrapper and API use case. My interactors work by producing an observable with a no parameter method. My API use case needs a parameter... I have to rethink my use case architecture. Class inheritance leads to class cohesion which I don't really like.

**Solution**
I decided to get rid of most of the use case inheritance. Each interactor is responsible for creating its own observable, determining what threads to subscribe on, then subscribing a subscriber. 