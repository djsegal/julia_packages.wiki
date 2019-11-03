+ `bundle install; RAILS_ENV=production rake assets:precompile; RAILS_ENV=production bin/delayed_job restart; whenever . --update-crontab; service unicorn restart;
`
+ `git fetch --all; git reset origin/master --hard`
+ `bundle install; bundle exec rake assets:precompile; RAILS_ENV=production bin/delayed_job restart; whenever . --update-crontab; rails restart`