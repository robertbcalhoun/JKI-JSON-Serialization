
Upstream has [rejected merging this feature](https://github.com/JKISoftware/JKI-JSON-Serialization/pull/8) so I am stuck maintaining as a fork.

Labview is difficult to merge, and git doesn't help. Here are the steps needed to merge from upstream master.

1) synchronize master with upstream. This can be done in github.

2) check out this branch.

3) make a new branch for the merge with `git checkout -b variant-attributes-1.1.5` etc.

4) `git checkout --theirs` for all conflicted files.

5) Ensure the follow files are still in the repo:
   * `src/Library/Variant Constant (empty object).vi`
   * `src/Deserializer/JSON Deserializer/Unflatten From String to Variant with Attributes.vi`

6) Add `src/Deserializer/JSON Deserializer/Unflatten From String to Variant with Attributes.vi`
   * Use add file... in the project view
   * Save the class.

7) Fix `src/Serializer/JSON Serializer/Flatten To String.vi`:
   * `git checkout --ours src/Serializer/JSON Serializer/Flatten To String.vi`
   * `mv "src/Serializer/JSON Serializer/Flatten To String.vi" "src/Serializer/JSON Serializer/Flatten To String.ours.vi"`
   * `git checkout --theirs src/Serializer/JSON Serializer/Flatten To String.vi`
   * Open `src/Serializer/JSON Serializer/Flatten To String.vi`. (This is `theirs`).
   * Add a new case for data type "void" (which previously threw an error, so we have not changed any other functionality).
   * Open `src/Serializer/JSON Serializer/Flatten To String.ours.vi`.
   * Copy the code for case "void" from `ours` to `Flatten To String.vi`.
   * Save
   * `git add "src/Serializer/JSON Serializer/Flatten To String.vi"`
   * `rm "src/Serializer/JSON Serializer/Flatten To String.ours.vi"`

8) Fix `src/Library/Unflatten From JSON String.vi`:
   * `git checkout --ours "src/Library/Unflatten From JSON String.vi"`
   * `mv "src/Library/Unflatten From JSON String.vi" "src/Library/Unflatten From JSON String.ours.vi"`
   * `git checkout --theirs "src/Library/Unflatten From JSON String.vi"`
   * Add the case structure to handle void types by copying the code from `ours`.
   * (Don't copy the whole VI, you'll just get labview project conflict problems.)
   * `git add "src/Library/Unflatten From JSON String.vi"`

9) Add
   * `test/Test Serialize Variant Attributes.vi` to the LVProj at Tests/Serialization
   * `test/Test Deserialize Variant Attributes.vi` to the LVProj at Tests/Deserialization
   * Save the project

10) Run the tests

11) Commit the changes


