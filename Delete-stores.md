## Error delete store

file `test/controller/store_controller_test.rb`

- [ ] Error test

```rb
  test "should delete a store" do
    sign_in @admin
    assert_difference("Store.count", -1) do
      delete store_path(stores(:store_one))
    end

    assert_redirected_to stores_path
    assert_equal flash[:notice], 'Store deleted ok'
  end
```

```sh
Error:
StoresControllerTest#test_should_delete_a_store:
ActiveRecord::InvalidForeignKey: PG::ForeignKeyViolation: ERROR:  update or delete on table "stores" violates foreign key constraint "fk_rails_b82b548cdd" on table "employees"
DETAIL:  Key (id)=(1) is still referenced from table "employees".

    app/controllers/stores_controller.rb:44:in `destroy'
    test/controllers/store_controller_test.rb:49:in `block (2 levels) in <class:StoresControllerTest>'
    test/controllers/store_controller_test.rb:48:in `block in <class:StoresControllerTest>'


rails test test/controllers/store_controller_test.rb:46
```

