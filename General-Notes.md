# For in Linked Lists
Can be made in the simplest form, that assumes that the object is a pointer to a linkedlist, and that the pointer has the `next` attribute, that also points to a linkedlist node.

```c
@foreach response->headers {
    if (@item->key && @item->value) {
        khttp_head(&kcgi_request, @item->key, "%s", @item->value);
    }
};
```
In this case, the item inside the iteraction will be `@item`. If we need to customize the item name, the syntax can be:

```c
@foreach header in response->headers {
    if (header->key && header->value) {
        khttp_head(&kcgi_request, header->key, "%s", header->value);
    }
};
```

In case we want to customize the next pointer name:

```c
@foreach header in response->headers using "->nxt" {
    if (headers->key && headers->value) {
        khttp_head(&kcgi_request, headers->key, "%s", headers->value);
    }
};
```

Also, should be possible to break the loop inside the code block:

```c
@foreach header in response->headers using "->nxt" {
    if (headers->key) {
        if (strcmp(headers->key, "breakhere") == 0) {
            break;
        }
    }
};
```

# Security
Also, we should take inconsideration the possibility of the last node be pointing to the first one, and create a circular list, in that case, creating an infinite loop. So we can define the amount of maximum iteration we should have:

```c
@foreach header in response->headers using "->nxt" maxiterations 50000 {
    if (headers->key && headers->value) {
        khttp_head(&kcgi_request, headers->key, "%s", headers->value);
    }
};
```