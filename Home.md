**ProTip:** To manually remove `Images` orphaned by a bulk delete of `APStory`s:  
```python
Image.objects.filter(apstory__isnull=True).delete()
```
