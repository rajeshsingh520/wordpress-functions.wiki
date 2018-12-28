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
