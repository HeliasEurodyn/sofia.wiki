```
on_composite_asset_ip_input(event){
    if(event.target.value == null || event.target.value == ''){
        return;
    }
    
    var match = event.target.value.match(/([0-9]|\.)$/g);
    if( match == null ) {
         event.target.value = event.target.value.substring(0, event.target.value.length-1);
    }
}
```


```
on_composite_asset_ip_focusout(event){
    var formFields = this.getFormFieldsByCode('composite_asset.ip');
    formFields[0]['formControlField']['message'] = '<div>* The ip must be on 000.000.000.000 format.</div>';
    
    var match = event.target.value.match(/^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$/g);
    if( match == null ) {
        formFields[0]['formControlField']['message'] = '<div class="ip-not-corrent">* The ip format is not correct. The ip must be on 000.000.000.000 format.</div>';
    } else {
        formFields[0]['formControlField']['message'] = '<div class="ip-corrent">* The ip format is correct.</div>';
    }
}
```