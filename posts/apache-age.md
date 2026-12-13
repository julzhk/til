Apache AGE
---

Postgres - the epitome of stable, boring workhorse, can be extended for the new demands of Agentic work: eg: Vectors and Graphs

* https://age.apache.org/getstarted/quickstart/
* https://github.com/pgvector/pgvector

Both came up in this [Agent-oriented Architecture seminar](https://learning.oreilly.com/live-events/agent-oriented-architecture/0642572319892/0642572475666/) : more on that fascinating talk another 
post.

---

And for our convenience: there's libraries to use them in our favourite ORMS : https://github.com/pgvector/pgvector-python.  Django + Vectors sounds convenient!

Sadly, nothing quite like this for AGE ([nearest thing](https://github.com/rhizome-ai/apache-age-python)) , but that's to be expected; it's not really ORM suited. (I'd try encapsulating queries into managers or into an access layer) 