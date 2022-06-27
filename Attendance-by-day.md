## error test: Attendance by day

```rb
  
  test 'should home check In' do
    sign_in !@admin

    patch attendances_path(employees(:employee_one)), params: {
      employee: { 
        private_number: 1
      } 
    }

    assert_redirected_to employee_path
    assert_equal flash[:notice], 'Succesfully check'
  end
```