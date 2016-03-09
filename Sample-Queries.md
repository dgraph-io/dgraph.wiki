1. Find all movies in which Angelina joulie has acted :  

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

"server_latency":{"json":"715.144µs","parsing":"1.362904ms","processing":"25.252821ms","total":"27.333561ms"}  

2. Kevin bacon query 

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

server_latency":{"json":"41.81694ms","parsing":"1.149263ms","processing":"238.474724ms","total":"281.444579ms"}

3. Name of the given UID

{
  me(_uid_: 0x223c69ea256f0eb2) {
    type.object.name.en 
  }
}

"server_latency":{"json":"70.883µs","parsing":"220.38µs","processing":"596.626µs","total":"892.931µs"}

4.

5.