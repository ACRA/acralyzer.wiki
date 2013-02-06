# Acralyzer security policy

CouchDB implements a low level [security model](http://guide.couchdb.org/draft/security.html) which you wouldn't describe as "flexible".

After a fresh install, a CouchDB instance is in "Admin Party" mode. This means that EVERYONE is admin, without any authentication, with full CRUD rights on all databases.

So the first thing you need to do is define an admin account. This can be done easily through the Futon UI (usually http://your.couchdb.host:port/_utils except on Cloudant where you can access it through the Cloudant dashboard... but Cloudant is never in Admin Party mode.).

Once you define an admin user, only admins can create/delete databases or "design documents" which represent the core application behaviors. Any other anonymous user can read/write/delete documents.

CoucApp developerscan 


