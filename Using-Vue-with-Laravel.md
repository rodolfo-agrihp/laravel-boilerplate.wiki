# Getting started

The Laravel 6 boilerplate ships with Vue bundled in. I followed these guides:

* https://blog.pusher.com/why-vuejs-laravel/
* https://dev.to/sustained/laravel-vue-4530

except that paths seem to have changed.
The `ExampleComponent.vue` file I started tweaking lives under `./resources/js/frontend/components/`.

After including updates from `dependabot`, I run

    $ npm run ci

# Include a data table

I decided to include a data table component and went for this one:
https://github.com/aquilesb/v-datatable-light
At this point, I only explored the UI, so I hard-coded the data.

# Pass data from Laravel to Vue

## Use a global window object

Implemented a toy example as follows:
https://github.com/rodolfo-agrihp/laravel-boilerplate/compare/c2956aa...7446075

### References

* https://zaengle.com/blog/layers-of-a-laravel-vue-application
* https://medium.com/@m_ramsden/passing-data-from-laravel-to-vue-98b9d2a4bd23
* https://dev.to/aschmelyun/four-ways-to-pass-data-from-laravel-to-vue-5d8m

As an [SO comment](https://stackoverflow.com/questions/51366437/best-practice-to-pass-data-from-laravel-to-vue-component) sums up,
what is the vision?
* Build the frontend in Vue and let Laravel act as a backend API?
* Include a few Vue components in a Laravel app?