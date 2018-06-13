# ProductCategory model

```
class ProductCategory(models.Model):

    ...

    class Meta:
        verbose_name = _('Category')
        verbose_name_plural = _('Categories')
```

## Fields

### Category name
```
name = models.CharField(_('Name'), max_length=255)
```
### Category logo
```
logo = models.ImageField(
        _("Logo"), upload_to='product_category_logos', max_length=255,
        blank=True, null=True)
```
### Category description
```
description = models.TextField(_('Description'), blank=True)
```