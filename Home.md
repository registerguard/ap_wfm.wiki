ProTip: To manually remove `Images` orphaned by a bulk delete of `APStory`s:  
`Image.objects.filter(apstory__isnull=True).delete()`
