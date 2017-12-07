Welcome to the rails101-nested wiki!
## 关键点

1.

`app/views/groups/index.html.erb`

      <% @groups.each do |group| %>
         <td><%= link_to(group.title, posts_path(group_id: group.id)) %></td>
      <% end %>


2.

`app/controllers/groups_controller.rb`

    def create
        @group = Group.find(params[:group_id])
        @post = @group.posts.new(post_params)
        if @post.save
          redirect_to posts_path(group_id: params[:group_id])
        else
          render :new
        end


3.

`app/views/groups/new.html.erb`

```
<%= form_for(@post, url: posts_path(group_id: @group.id)) do |f| %>
```

