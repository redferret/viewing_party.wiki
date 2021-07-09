### Viewing Party Project Wiki

#### Fixtures with Feature Testing and setting up an API endpoint and call

Feature tests can be tested with API calls by stubbing and mocking the request and API call. This is done with the `webmock` gem. The gem disables rails from being able to actually send real HTTP requests when the environment is in TEST mode. If you don't stub the request your tests will always fail unless you stub the request.

To setup a stub on an HTTP request on an API call do the follow...

1. Make sure to have the endpoint helper defined in the file `app/services/movies_api/endpoints.rb`, if you need to concat additional stuff to your endpoint you can pass that into this helper.
```rb
module Endpoints
  def api_endpoint
    'https://api.themoviedb.org/3/'.freeze
  end

  def top_rated_movies_endpoint
    'movie/top_rated'.freeze
  end

  def search_by_title_endpoint
    'search/movie'.freeze
  end

  def trending_movies_endpoint
    'trending/movie/week'.freeze
  end

  # define your endpoint

end

```

2. TDD your API endpoint, navigate to the `spec/services/api_calls_spec.rb` to write your test
```rb
require 'rails_helper'

RSpec.describe 'API Calls' do
  describe 'api call,' do
    describe '::top_rated_movies' do
      it 'returns the results for top rated movies' do
        movies = MoviesAPI::Client.top_rated_movies

        expect(movies).to be_an Array
        expect(movies.first['title']).to eq 'The Shawshank Redemption'
        expect(movies.first['vote_average']).to eq 8.32
      end
    end
    
    describe '::search_by_title' do
      it 'returns the search results for movies' do
        movies = MoviesAPI::Client.search_by_title('Movie Title')
    
        expect(movies).to be_an Array
        expect(movies.first['title']).to eq 'The Avengers'
        expect(movies.first['vote_average']).to eq 7.33
      end
    end

    # add your api test here

  end
end
```

3. Setting up your stubbed http request and test data for feature tests
> 1. Create a mock json response by adding a JSON file in `spec/support/fixtures/mock_response_data/`. You can copy the example request data from the API documentation on the API endpoint into a JSON file.
> 2. Create your stub in the file `spec/support/fixtures/movies_api_stubs.rb`
```rb
RSpec.configure do |config|
  config.before(:each) do
    test_headers = {
      'Accept'=>'*/*',
      'Accept-Encoding'=>'gzip;q=1.0,deflate;q=0.6,identity;q=0.3',
      'User-Agent'=>'Faraday v1.5.0'
    }

    search_by_title_mock_path = EndpointStitch::stitch(MoviesAPI::Client::search_by_title_endpoint) << '&query=Movie%20Title'
    top_rated_movies_mock_path = EndpointStitch::stitch(MoviesAPI::Client::top_rated_movies_endpoint)
    test_endpoint_path = EndpointStitch::stitch('test/endpoint')
    trending_movies_mock_path = EndpointStitch::stitch(MoviesAPI::Client::trending_movies_endpoint)

    # 1. Add your path variable similar to the above variables
    
    search_movies_mock_data = MoviesAPIMock::get('search_movie_result.json')
    top_movies_mock_data = MoviesAPIMock::get('top_rated_movies.json')
    test_endpoint_data = MoviesAPIMock::get('test_endpoint.json')
    trending_movies_mock_data = MoviesAPIMock::get('trending_movies.json')

    # 2. Add your variable to hold the mocked data from the JSON file your created

    stub_request(:get, search_by_title_mock_path).
      with(headers: test_headers).to_return(status: 200, body: search_movies_mock_data, headers: {})

    stub_request(:get, top_rated_movies_mock_path).
      with(headers: test_headers).to_return(status: 200, body: top_movies_mock_data, headers: {})

    stub_request(:get, test_endpoint_path).
      with(headers: test_headers).to_return(status: 200, body: test_endpoint_data, headers: {})

    stub_request(:get, trending_movies_mock_path).
      with(headers: test_headers).to_return(status: 200, body: trending_movies_mock_data, headers: {})

    # 3. Stub the request similar to the ones above

  end
end

```
4. Next write your API call in the file `app/services/movies_api/api_calls.rb`
```rb
require_relative 'endpoints'

module ApiCalls
  extend Endpoints

  def top_rated_movies
    response = get top_rated_movies_endpoint
    response['results']
  end

  def search_by_title(title)
    response = get search_by_title_endpoint, params: {
      query: title
    }
    response['results']
  end

  def trending_movies
    response = get trending_movies_endpoint
    response['results']
  end

  # add your API call here

end

```

You are all done, now you can implement your API call in your controllers like this
```rb
class Users::MoviesController < ApplicationController
  def index
    @movies = []
    if params[:search_by_rating].present?
      @movies = MoviesAPI::Client.top_rated_movies # <------------- Your API call
    elsif params[:movie_title].present?
      @movies = MoviesAPI::Client.search_by_title(params[:movie_title])
    else
      flash[:notice] = 'Discover Movies to Watch!'
    end
  end

  def show; end
end
```
And you can do your feature testing as normal without having to worry about hitting the API for real.
