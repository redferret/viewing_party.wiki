### Viewing Party Project Wiki

#### Fixtures with Feature Testing and setting up an API endpoint and call

Feature tests can be tested with API calls by stubbing and mocking the request and API call. This is done with the `webmock` gem. The gem disables rails from being able to actually send real HTTP requests when the environment is in TEST mode. If you don't stub the request your tests will always fail unless you stub the request.

To setup a stub on an HTTP request on an API call do the follow...

1. Make sure to have the endpoint string constant defined in the file `app/services/movies_api/endpoints.rb`
```rb
module Endpoints
  API_ENDPOINT = 'https://api.themoviedb.org/3/'.freeze

  TOP_RATED_MOVIES_ENDPOINT = 'movie/top_rated'.freeze
  SEARCH_BY_TITLE_ENDPOINT = 'search/movie'.freeze
  # Your endpoint constant here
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

    search_by_title_mock_path = EndpointStitch::stitch(MoviesAPI::Client::SEARCH_BY_TITLE_ENDPOINT) << '&query=Movie%20Title'
    top_rated_movies_mock_path = EndpointStitch::stitch(MoviesAPI::Client::TOP_RATED_MOVIES_ENDPOINT)

    # Define your path similar to the above mock paths

    search_movies_mock_data = MoviesAPIMock::get('search_movie_result.json')
    top_movies_mock_data = MoviesAPIMock::get('top_rated_movies.json')

    # Define your mock data using MoviesAPIMock::get method to load the json file

    stub_request(:get, search_by_title_mock_path).
      with(headers: test_headers).to_return(status: 200, body: search_movies_mock_data, headers: {})

    stub_request(:get, top_rated_movies_mock_path).
      with(headers: test_headers).to_return(status: 200, body: top_movies_mock_data, headers: {})

    # Stub the Request here similar to the `stub_request` above
  end
end
```
4. Next write your API call in the file `app/services/movies_api/api_calls.rb`
```rb
module ApiCalls
  include Endpoints

  def top_rated_movies
    response = get TOP_RATED_MOVIES_ENDPOINT
    response['results']
  end

  def search_by_title(title)
    response = get SEARCH_BY_TITLE_ENDPOINT, params: {
      query: title
    }
    response['results']
  end

  # Add your API call here utilizing your endpoint string constant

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
