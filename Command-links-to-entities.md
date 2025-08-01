
По команде `/filter_<id>` открывается карточка сущности

```python
@Client.on_message(
    filters.regex(r'^/filter_(\d+)$') & custom_filters.admin_only
)
async def command_detail_filter(_, message: Message = None):
    # filter_id = int(message.matches[0].groups()[0])
    filter_id = int(message.text.lstrip('/filter_'))
    filter_obj: Filter = Filter.get(filter_id)

    source_obj = filter_obj.source
    if source_obj:
        category_obj = source_obj.category
        menu = Menu(f'/c/{category_obj.id}/s/{source_obj.id}/ft/{filter_obj.type}/f/{filter_id}/')
    else:
        menu = Menu(f'/ft/{filter_obj.type}/f/{filter_id}/')

    if is_admin(message.from_user.id):
        if filter_obj.type in (
            FilterType.ENTITY_TYPE.value,
            FilterType.MESSAGE_TYPE.value,
        ):
            menu.add_row_button('✖️', ':delete')
        else:
            menu.add_row_many_buttons(('📝', ':edit'), ('✖️', ':delete'))

    text = await menu.get_text(filter_obj=filter_obj)
    await message.reply(
        text=text,
        reply_markup=menu.reply_markup,
        disable_web_page_preview=True,
    )
```
