# Template file
```html
<script id="resource_tmpl" type="text/x-jsrender">
        <div class="pisol_grid">
            <div class="pisol_grid">
                <div>
                    <a class="button remove_resource_to_push" href="javascript:void(0);"><span class="dashicons dashicons-dismiss pi-icon"></span>Remove</a>
                </div>
                <div>
                    <select name="http2_push_general_list[{{: count}}][as]" data-link="{{: as}}">
                        <option value="script" {{if as == 'script'}}selected="selected"{{/if}}>script</option>
                        <option value="style" {{if as == 'style'}}selected="selected"{{/if}}>style</option>
                        <option value="audio" {{if as == 'audio'}}selected="selected"{{/if}}>audio</option>
                        <option value="embed" {{if as == 'embed'}}selected="selected"{{/if}}>embed</option>
                        <option value="fetch" {{if as == 'fetch'}}selected="selected"{{/if}}>fetch</option>
                        <option value="font" {{if as == 'font'}}selected="selected"{{/if}}>font</option>
                        <option value="image" {{if as == 'image'}}selected="selected"{{/if}}>image</option>
                        <option value="object" {{if as == 'object'}}selected="selected"{{/if}}>object</option>
                        <option value="video" {{if as == 'video'}}selected="selected"{{/if}}>video</option>
                    </select>
                </div>
            </div>
            <div class="w100">
                <input type='text' name="http2_push_general_list[{{: count}}][url]" value="{{: url}}">
            </div>
        </div>
        </script>
```

# Js code

```js
function pi_new_field(
      stored_value_array,
      list_container,
      tmpl,
      add_btn,
      default_data,
      remove_row
    ) {
      this.stored_value_array = stored_value_array;
      this.list_container = list_container;
      this.tmpl = tmpl;
      this.add_btn = add_btn;
      this.default_data = default_data;
      this.remove_row = remove_row;
      /**
       * populating based on stored value
       */
      if (typeof window[this.stored_value_array] != "undefined") {
        this.count =
          window[this.stored_value_array].length == 0
            ? 0
            : window[this.stored_value_array].length;

        jQuery("#" + this.list_container).append(
          jQuery("#" + this.tmpl).render(
            window[this.stored_value_array].map(function(val, index) {
              console.log({ count: index, value: val });
              return { count: index, value: val };
            })
          )
        );
      }

      /**
       * Adding
       */
      $("#" + this.add_btn).click(() => {
        var data = {
          count: this.count,
          value: this.default_data
        };
        var template = $.templates("#" + this.tmpl);
        var htmlOutput = template.render(data);
        $("#" + this.list_container).append(htmlOutput);
        this.count++;
      });

      /**
       * Removing
       */
      $(document).on("click", "." + this.remove_row, e => {
        var selected = $(e.currentTarget).parent();
        selected.remove();
        this.count--;
      });
    }

    /**
     * general push list resources
     */
    new pi_new_field(
      "general_push_list",
      "push-resource-list",
      "resource_tmpl",
      "add_resource_to_push",
      {
        url: "",
        as: "",
        to: ""
      },
      "remove_resource_to_push"
    );
```
