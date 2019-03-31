API http://one-drupal-demo.technikh.com/onedrupal/api/v1/content?search_keys=chicago

param: ?search_keys=chicago

Add auto complete search box to RecyclerView list of content at https://github.com/onedrupal/One-Drupal-Android/blob/master/app/src/main/res/layout/fragment_ad_redsox.xml

https://github.com/onedrupal/One-Drupal-Android/blob/a02775001a24af710435f973fa36c5d3a56585a0/app/src/main/java/com/technikh/onedrupal/activities/ActivityDashboard.java#L394
`ArrayList<MyObject> categories = new ArrayList<>();`
`categories.add(child);`
`constructTree();`

https://github.com/natario1/Autocomplete 

http://one-drupal-demo.technikh.com/onedrupal/content?search_keys=red&category_uuid=a3aeab28-3b45-4afa-a614-04503a94ec0a

http://one-drupal-demo.technikh.com/onedrupal/api/v1/content?page=0&category_uuid=a3aeab28-3b45-4afa-a614-04503a94ec0a


TreeView https://github.com/bmelnychuk/AndroidTreeView


http://drupal-8-6-10.dd:8083/entity/field_storage_config/node.field_tags
http://drupal-8-6-10.dd:8083/entity/field_config/node.article.field_tags

http://one-drupal-demo.technikh.com/onedrupal/content/all/20+17?search_keys=red
The depth will match nodes tagged with terms in the hierarchy. For example, if you have the term "fruit" and a child term "apple", with a depth of 1 (or higher) then filtering for the term "fruit" will get nodes that are tagged with "apple" as well as "fruit". If negative, the reverse is true; searching for "apple" will also pick up nodes tagged with "fruit" if depth is -1 (or lower).