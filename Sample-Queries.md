1. Find all movies in which Angelina joulie has acted :  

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

2. Kevin bacon query  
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

3. Name of the given UID
```
{
  me(_uid_: 0x223c69ea256f0eb2) {
    type.object.name.en 
  }
}
```

4. Steven Spielberg query 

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
