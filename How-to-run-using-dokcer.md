1. Install docker and docker compose.
1. Clone the app.
1. Run the follow commands:
> ```
> $ docker build --build-arg USER_ID=$(id -u) --build-arg GROUP_ID=$(id -g) .
> $ cp config/application.yml.example config/application.yml
> $ docker-compose run --rm web bundle install
> $ docker-compose run --rm web bundle exec rails db:create
> $ docker-compose run --rm web bundle yarn install
> $ docker-compose run --rm web bundle exec rails db:migrate
> $ docker-compose run --rm web bundle exec rails db:seed
> $ docker-compose up -d web
> ```