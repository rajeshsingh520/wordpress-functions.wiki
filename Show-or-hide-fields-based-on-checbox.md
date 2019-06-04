```javascript
function showOrhideWhenEnabled(elements_to_hide_show, based_on_this_element, what_to_do = "show") {
		jQuery(based_on_this_element).on("change", function () {
			if (what_to_do == "show") {

				if (jQuery(this).is(":checked")) {
					jQuery(elements_to_hide_show).fadeIn();
				} else {
					jQuery(elements_to_hide_show).fadeOut();
				}
			}

			if (what_to_do == "hide") {

				if (jQuery(this).is(":checked")) {
					jQuery(elements_to_hide_show).fadeOut();
				} else {
					jQuery(elements_to_hide_show).fadeIn();
				}
			}
		});

		jQuery(based_on_this_element).trigger('change');
	}
```