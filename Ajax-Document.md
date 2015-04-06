<code>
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
</code>