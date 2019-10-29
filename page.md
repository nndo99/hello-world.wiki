```
function modalActualizar() {
    $("#tbl_modal tbody").on('click', '.estado', function () {
        var id = $(this).data("id");
        $("#btn_actualizar").attr("data-id", id);
        $('#modal_actualizar').modal("show");
        $.each(despacho.documentos, function (i, item) {
            if (item.id === id) {
                $("#txt_transportista").val(item.empresaLogistica);
                $("#txt_num_seguimiento").val(item.tracking_number);
                $("#cmb_estado_actualizar").val(item.estado);
            }
        });
    });
}
```