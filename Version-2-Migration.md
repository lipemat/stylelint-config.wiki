## Breaking Change

New rules are introduced which will require existing CSS to be rewritten or `stylint --fix` to be run.

- All CSS properties need be ordered alphabetically.
- All CSS custom-properties declarations must be at the top of their block.

On existing projects, you may want to turn the rules off in your `.stylelintrc`. 

```.stylelintrc
{
   "rules": {
       "order/order": null
   }
}
```