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