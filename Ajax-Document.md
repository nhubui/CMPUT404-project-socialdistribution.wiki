Ajax Queries:

**Category updates** [post.html](https://github.com/nhubui/CMPUT404-project-socialdistribution/blob/master/post/templates/post.html)

    function categoryRequest(post_id, value, method, list) {
        $.ajax({
            type: method,
            async: false, //for allowing returning of values
            url: "{% url 'category_index' %}",
            data: {'post_id': post_id,
                'category_name': value},
            success: function(json) {
                modifyCategoryList(method, value, list);
                return true;
            },
            error: function() {
                return false;
            }
        });
    }

   This functions sends a post/delete request to the category api to either add or delete a category for a post.


**Comment creation** [post.html](https://github.com/nhubui/CMPUT404-project-socialdistribution/blob/master/post/templates/post.html)

    $('.createComment').submit(function (e) {
            $.post('/comment/', $(this).serialize(), function (comment) {
                $('#commentList-' + comment.postId).append("<div id=\"comment-" + comment.guid + "\" class=\"commentInfo row\">" +
                " <div class=\"col-xs-1 no-gutter\">" +
                " <img class=\"commentProfileImg\" src=\"http://www.b2match.com/assets/fallback/default.png\">" +
                " </div>" +
                " <div class=\"col-xs-10 no-gutter\">" +
                " <span class=\"commentName\">" +
                " <a href=\"/author/" + comment.author.id + "/posts/\">" + comment.author.displayname + "</a>" +
                " </span>" +
                " <span class=\"commentBullet\"> &bull; </span>" +
                " <span class=\"commentTime\">" + comment.timeSince + "</span>" +
                " <p class=\"commentText\">" + comment.comment + "</p>" +
                " </div>" +
                " <div class=\"col-xs-1 no-gutter deleteComment\">" +
                " <a onclick=\"deleteComment('" + comment.guid + "')\" class=\"close pull-right pointer\">×</a>" +
                " </div>" +
                " <hr>" +
                " </div>");

                $('#addComment-' + comment.postId).val('');
            });
            e.preventDefault();
        });

This function calls the comment api to add a comment to a specific post, if the comment addition succeeds, the UI is updated via AJAX.


**Post deletion** [post.html](https://github.com/nhubui/CMPUT404-project-socialdistribution/blob/master/post/templates/post.html)

    function deletePost(post_id) {
        bootbox.confirm("You sure you want to delete this post?", function(res){
            if (res) {
                $.ajax({
                    type: remove,
                    url: "{% url 'post_index' %}",
                    data: {'post_id': post_id},
                    success: function(json) {
                        $('#post-'+post_id).hide();
                    }
                });
            }
        });
    }

This function deletes a post via AJAX with the given post_id. If the deletion is successful, the UI is updated to reflect the outcome. This is to prevent choppy reloads.

**Comment deletion** [comment.html](https://github.com/nhubui/CMPUT404-project-socialdistribution/blob/master/post/templates/comment.html)
    
    function deleteComment(comment_id) {
        $.ajax({
            type: remove,
            url: "{% url 'comment_index' %}",
            data: {'comment_id': comment_id},
            success: function(json) {
                $('#comment-'+comment_id).hide();
            }
        });
    }

The function takes in a comment_id and whenever it is called, it sends a DELETE request for the comment API. If the deletion is successful, the comment is hidden in the UI to give a sense that the comment has be removed.

 