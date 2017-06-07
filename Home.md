# will_paginate documentation

This is the official home for will_paginate library; a collection of extensions for the database layer that enable paginated queries, and view helpers for popular frameworks that render pagination links. With proper combination of view helpers and CSS styling, the final result can look like this:

[<img width=431 alt="will_paginate sample rendering" src="https://cloud.githubusercontent.com/assets/887/7012101/d9dff3b8-dcae-11e4-8c33-52f5fa2b615e.png">][sample]

To get started, see [[Installation instructions|installation]].


## Usage examples

``` ruby
## perform a paginated query:
@posts = Post.paginate(:page => params[:page])

# or, use an explicit "per page" limit:
Post.paginate(:page => params[:page], :per_page => 30)

## render page links in the view:
<%= will_paginate @posts %>
```

And that's it! You're done. You just need to add some CSS styles to [make those pagination links prettier][sample].

You can customize the default "per_page" value:

``` ruby
# for the Post model
class Post
  self.per_page = 10
end

# set per_page globally
WillPaginate.per_page = 10
```

### New in Active Record 3

``` ruby
# paginate in Active Record now returns a Relation
Post.where(:published => true).paginate(:page => params[:page]).order('id DESC')

# the new, shorter page() method
Post.order('created_at DESC').page(params[:page])
```

## Usage in Sinatra

``` ruby
# classic sinatra app style
require "sinatra"
require "will_paginate"

# you can now use `will_paginate` helper in your views
```

Or:

``` ruby
require "sinatra/base"
require "will_paginate/view_helpers/sinatra"

class MyApp < Sinatra::Base
  register WillPaginate::Sinatra
end
```

[sample]: http://mislav.github.io/will_paginate/
