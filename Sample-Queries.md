* Find all movies in which Angelina Jolie has acted :  

```
{
  me(_xid_: m.0f4vbz) {
    type.object.name.en
    film.actor.film {
      film.performance.film {
        type.object.name.en
      }
    }
  }
}
``` 

* All the actors (filmwise) who acted in movies in which Kevin Bacon was a part 
```
{
  me(_xid_: m.04954) {
    type.object.name.en
    film.actor.film {
      film.performance.film {
        type.object.name.en
        film.film.starring {
          film.performance.actor {
            type.object.name.en
          }
        }
      }
    }
  }
}
```

* Name of the given UID, and it's external ID
```
{
  me(_uid_: 0x223c69ea256f0eb2) {
    type.object.name.en
    _xid_
  }
}
```

* Details of all the movies directed by Steven Speilberg like release date, actors, genre etc.

```
{
  me(_xid_: m.06pj8) {
    type.object.name.en
    film.director.film {
      type.object.name.en
      film.film.initial_release_date
      film.film.country
      film.film.starring {
        film.performance.actor {
          film.director.film {
            type.object.name.en
          }
          type.object.name.en
        }
        film.performance.character {
          type.object.name.en
        }
      }
      film.film.genre {
        type.object.name.en
      }
    }
  }
}
```
* A large query : All the actors who ever acted with actors who acted with Kevin Bacon
```
{
  me(_xid_: m.04954) {
    type.object.name.en
    film.actor.film {
      film.performance.film {
        type.object.name.en
        film.film.starring {
          film.performance.actor {
            type.object.name.en
            film.actor.film {
              film.performance.film {
                type.object.name.en
                film.film.starring {
                  film.performance.actor {
                    type.object.name.en
                  }
                }
              }
            }
          }
        }
      }
  }
}
```
* Genre of all the movies directed by Steven Spielberg
```
{
  me(_xid_: m.06pj8) {
    type.object.name.en
    film.director.film  {
      film.film.genre {
        type.object.name.en
      }
    }
  }
}
```
* Genre of all the movies acted by actor X
* All the movies acted by Brad Pitt
```
{
  me(_xid_: m.0c6qh) {
    type.object.name.en
    film.actor.film {
      film.performance.film {
        type.object.name.en
        type.object.name.ru
      }
    }
  }
}
```
* Countries Brad Pitt has acted in
```
{
  me(_xid_: m.0c6qh) {
    type.object.name.en
    film.actor.film {
        film.performance.film {
          film.film.country {
              type.object.name.en
          }
        }
    }
  }
}
```
* Name of characters played by Brad Pitt 
```
{
  me(_xid_: m.0c6qh) {
    type.object.name.en
    film.actor.film {
        film.performance.character {
          type.object.name.en
        }
    }
  }
}
```
* List of directors with whom an actor has worked