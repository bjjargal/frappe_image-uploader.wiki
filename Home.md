Welcome to the frappe_image-uploader wiki!
ene bol api aaar zurag hadgalah function

    @frappe.whitelist(allow_guest=True)
    def insert_image(**kwargs):
        from frappe.handler import upload_file
        image = upload_file()
        doc = frappe.get_doc(image.attached_to_doctype, image.attached_to_name)
        doc.attach_image_1 = image.file_url
        doc.save()

ene bol base 64 zurag oruulah


    @frappe.whitelist(allow_guest=True)
    def upload_dan_image():
        ret = None
        try:
            ret = frappe.get_doc(
                {
                    "doctype": "File",
                    "attached_to_name": "6227fac9c4",
                    "attached_to_doctype": "test",
                    "attached_to_field": "attach_image_1",
                    "file_url": "/private/dan/test_dan.png",
                    "file_name": "test_dan.png",
                    "is_private": 1,
                    "content": {'end base 64 code bna'}
                    "decode": True,
                }
            )
            # ret.flags.ignore_permissions = True
            ret.save()
        return ret
    except:
        ret = None
        frappe.db.rollback()