# Making a Reskin Pack
1. Create a folder at `Puck/reskinpacks/YourReskinPack`.
2. Create a new file in this folder called `reskinpack.json`.
3. Place the textures you want to include with your pack inside this folder, organized however makes the most sense to you.
4. Open the `reskinpack.json` file in a plain-text editor, such as VS Code or Notepad++. Do not use Wordpad or Word.
5. Copy and paste the following template:
```json
{
  "name": "Stellaric's Reskins",
  "unique-id": "stellarics-reskins",
  "version": "1.0.0",
  "pack-format": 1,
  "reskins": [
    {
      "type": "stick_attacker",
      "name": "Marbled Red, Modified",
      "path": "textures/sticks/attacker/marbled-red.png"
    }
  ]
}
```
6. Modify the `name` and `unique-id` fields.
   - Choose whatever name you would like your pack to show up as within Toaster's Reskin Loader as the name.
   - Choose a `unique-id` that is related to that name.
   - The `unique-id` should not have any spaces or non-standard characters (only alphanumeric and dashes or underscores).
   - You may modify `version` as you update your pack, but it is not currently used by Toaster's Reskin Loader.
   - Do not modify `pack-format`; this is used internally by Toaster's Reskin Loader.
7. 