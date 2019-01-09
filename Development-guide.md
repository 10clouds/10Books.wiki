10Books is built on top of [Phoenix](https://phoenixframework.org/), some parts of the app are using [react](https://reactjs.org/) and [redux](https://redux.js.org/). 

In order to launch development version, you need Elixir, Node.js and PostgresSQL installed on your OS. Then, run following:
1. `mix deps.get` to install Elixir dependencies
2. `cd assets && yarn && cd ..` to install JavaScript dependencies
3. `mix do ecto.create, ecto.migrate` to setup database
4. `mix phx.server` to start local server
5. `psql -U postgres -d lib_ten_dev < priv/repo/postgres_dump.sql` to load seed data

## High level arhitecture overview
#### Routing and layout
Done with phoenix to speed up MVP development. 
Because of that we have a mix of back-end html and react html, therefore CSS is written using SCSS and BEM naming convention instead of css-in-js, commonly used with react apps.

#### Authentication
Done using `ueberauth` package and phoenix html views. In order to use the app, user must be logged in using google account with domain matching `allowed_google_auth_domains`. 

There are 2 types of users:
* `default` - can do everything in "Library" section + suggest and vote for books in "Orders" section. 
* `Admin` - default + can edit books, manage categories and assign new admins.

#### Orders, Library and All
React components rendered inside phoenix layout. When component is initialized, it will join related [phoenix channel](https://hexdocs.pm/phoenix/channels.html) and start receiving information in real time.

Eacth time there's `INSERT`, `UPDATE` or `DELETE` on related tables, PostgreSQL will trigger `NOTIFY` command with `category_updated, category_id` or `product_updated, product_id`.

`postgres_listener.ex` is listening for those events and forwards information to related channels. Channel then will fetch required data and push new message to the client.

#### Admin
Only user with `is_admin: true` flag can access. Fully done with phoenix controllers and views, without single line of javascript.

## Local demo with `docker-compose.yml`
1. Run `docker-compose up` to boot the app. It will spawn on http://localhost:4000
2. Run `cat priv/repo/postgres_dump.sql | docker exec -i YOUR_CONTAINER_ID psql -U postgres` to upload seed data. Where `YOUR_CONTAINER_ID` is a container id from `docker ps`