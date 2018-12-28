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
jQuery(document).ready(function($){
		if(typeof general_push_list != 'undefined'){
                var count = (general_push_list.length == 0) ? 0 : general_push_list.length+1;
		jQuery("#push-resource-list").append(
				
			jQuery("#resource_tmpl").render(
				
					general_push_list.map(function(val,index){
						return {count:index, url: val.url, as: val.as};
					})
				
			)

		);
		}
		
		$("#add_resource_to_push").click(function(){
			var data = {
				count: count,
				url:"",
				as:""
			}
			var template = $.templates("#resource_tmpl");
			var htmlOutput = template.render(data);
			$( "#push-resource-list" ).append(htmlOutput);
			count++
		});

		$(document).on("click",".remove_resource_to_push", function(){
			var selected = $(this).parent().parent().parent();
			selected.remove();
			count--;
		});
	});

```
