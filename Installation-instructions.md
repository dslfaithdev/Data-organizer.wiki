This repository is the core of the sincere system. It requires crawled data, for instance from the [SocialCrawler - Citron](https://github.com/dslfaithdev/SocialCrawler).

Requirements:

* MySQL database
* A running [Sphinix search engine](http://sphinxsearch.com/) installation
* Web server with PHP5 and Python cgi support
* The following modules for Python
  * numpy + scipy (`pip install git+http://github.com/scipy/scipy/`)
  * igraph (`pip install python-igraph`)

The following steps are required to get sincere to work.

1. Make sure to configure a MySQL database with the schema found in [db.sql](https://github.com/dslfaithdev/Data-organizer/blob/master/db-sql/db.sql) i.e. `mysql <database> < db.sql`
2. Configure Sphinix using the file `db-sql/sphinix.conf` as base. In general only the `source sincere` section needs to be updated, with your MySQL info, and line `20` and `29`, with the path to where you like to store your search database.
3. Place the contents of `SearchEngine` in a web accessible folder and modify `q.php` according to your DB- and Sphinix configuration (line 15-23 as of [@f028d54f4](https://github.com/dslfaithdev/Data-organizer/blob/f028d54f4/SearchEngine/q.php).  
_Optional_  
4. Modify line `82` in `/cgi-bin/comments.py` according to your DB configuration (to get comment separation to      work). (The line looking like this: `con = mdb.connect('localhost', 'sincere-read', '', 'sincere')`).
5. Copy `api/db-dist.php` to `api/db.php` and modify according to your DB configuration.  
  
___  



To populate the Database (given that you have crawled data in the same format as our Citron Crawler) there are helper scripts in `Data-organizer/data-organizer`. A simple use case to load new data to the database is just to modify all three occurrence of `new mysqli("localhost", "root", "", "sincere"` according to your DB configuration and simply run 

`php parseDir.php <output dir from Citron>`

this will fill the database with all crawled data found in your `output dir from Citron`.

