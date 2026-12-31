# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: leave/leave-management.spec.ts >> Leave Management Tests >> Check leave entitlements are displayed per leave type
- Location: tests/leave/leave-management.spec.ts:65:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('.oxd-table').or(locator('.orangehrm-horizontal-padding').filter({ hasText: 'No Records Found' })).first()
Expected: visible
Timeout: 30000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 30000ms
  - waiting for locator('.oxd-table').or(locator('.orangehrm-horizontal-padding').filter({ hasText: 'No Records Found' })).first()

```

```yaml
- complementary:
  - navigation "Sidepanel":
    - link "client brand banner":
      - /url: https://www.orangehrm.com/
      - img "client brand banner"
    - textbox "Search"
    - button ""
    - separator
    - list:
      - listitem:
        - link "Admin":
          - /url: /web/index.php/admin/viewAdminModule
      - listitem:
        - link "PIM":
          - /url: /web/index.php/pim/viewPimModule
      - listitem:
        - link "Leave":
          - /url: /web/index.php/leave/viewLeaveModule
      - listitem:
        - link "Time":
          - /url: /web/index.php/time/viewTimeModule
      - listitem:
        - link "Recruitment":
          - /url: /web/index.php/recruitment/viewRecruitmentModule
      - listitem:
        - link "My Info":
          - /url: /web/index.php/pim/viewMyDetails
      - listitem:
        - link "Performance":
          - /url: /web/index.php/performance/viewPerformanceModule
      - listitem:
        - link "Dashboard":
          - /url: /web/index.php/dashboard/index
      - listitem:
        - link "Directory":
          - /url: /web/index.php/directory/viewDirectory
      - listitem:
        - link "Maintenance":
          - /url: /web/index.php/maintenance/viewMaintenanceModule
      - listitem:
        - link "Claim":
          - /url: /web/index.php/claim/viewClaimModule
          - img
          - text: Claim
      - listitem:
        - link "Buzz":
          - /url: /web/index.php/buzz/viewBuzz
- banner:
  - heading "Leave" [level=6]
  - heading "/ Entitlements" [level=6]
  - link "Upgrade":
    - /url: https://orangehrm.com/open-source/upgrade-to-advanced
    - button "Upgrade"
  - list:
    - listitem:
      - img "profile picture"
      - paragraph: OrangeHRM Admin
      - text: 
  - navigation "Topbar Menu":
    - list:
      - button ""
- heading "My Leave Entitlements" [level=5]
- button ""
- separator
- text: Leave Type -- Select --  Leave Period -- Select -- 
- separator
- button "Search"
- paragraph: OrangeHRM OS 5.9.1
- paragraph:
  - text: © 2005 - 2026
  - link "OrangeHRM, Inc":
    - /url: http://www.orangehrm.com
  - text: . All rights reserved.
```

# Test source

```ts
  48  | 
  49  |   async gotoMyEntitlements() {
  50  |     // Navigate straight to the view instead of driving the Leave top-bar menu,
  51  |     // matching gotoApplyLeave and gotoMyLeave directly above.
  52  |     //
  53  |     // That menu does not render in this build - `.oxd-topbar-body-nav li`,
  54  |     // `.oxd-topbar-body-nav a` and `.oxd-topbar-body-nav-tab` all match zero
  55  |     // elements on every leave page - so clicking through it could never have
  56  |     // worked. The test spent 30 seconds timing out on a menu item that does not
  57  |     // exist, and reported it as though entitlements were broken.
  58  |     await this.page.goto('/web/index.php/leave/viewMyLeaveEntitlements');
  59  |     await this.page.waitForLoadState('domcontentloaded');
  60  |   }
  61  | 
  62  |   async hasLeaveBalance(): Promise<boolean> {
  63  |     const noBalance = await this.noLeaveBalanceMessage.isVisible({ timeout: 3000 }).catch(() => false);
  64  |     return !noBalance;
  65  |   }
  66  | 
  67  |   async selectLeaveType(leaveType: string) {
  68  |     // Check if the dropdown is present (it won't be if no leave balance)
  69  |     const isDropdownVisible = await this.leaveTypeDropdown.isVisible({ timeout: 5000 }).catch(() => false);
  70  |     if (!isDropdownVisible) {
  71  |       return false;
  72  |     }
  73  |     await this.leaveTypeDropdown.click();
  74  |     const option = this.page.locator('.oxd-select-option').nth(1);
  75  |     
  76  |     // Check if any leave types exist
  77  |     const hasOptions = await option.isVisible({ timeout: 5000 }).catch(() => false);
  78  |     if (!hasOptions) {
  79  |       return false;
  80  |     }
  81  |     
  82  |     await option.click();
  83  |     return true;
  84  |   }
  85  | 
  86  |   async setFromDate(date: string) {
  87  |     await this.fromDateInput.clear();
  88  |     await this.fromDateInput.fill(date);
  89  |     await this.fromDateInput.press('Escape');
  90  |   }
  91  | 
  92  |   async setToDate(date: string) {
  93  |     await this.toDateInput.clear();
  94  |     await this.toDateInput.fill(date);
  95  |     await this.toDateInput.press('Escape');
  96  |   }
  97  | 
  98  |   async applyForLeave(leaveType: string, fromDate: string, toDate: string, comment?: string): Promise<boolean> {
  99  |     await this.gotoApplyLeave();
  100 | 
  101 |     // Check if the user has leave balance
  102 |     const hasBalance = await this.hasLeaveBalance();
  103 |     if (!hasBalance) {
  104 |       return false; // No leave balance available
  105 |     }
  106 | 
  107 |     const selected = await this.selectLeaveType(leaveType);
  108 |     if (!selected) {
  109 |       return false;
  110 |     }
  111 | 
  112 |     await this.setFromDate(fromDate);
  113 |     await this.setToDate(toDate);
  114 | 
  115 |     if (comment) {
  116 |       await this.commentsInput.fill(comment);
  117 |     }
  118 | 
  119 |     await this.applyButton.click();
  120 |     return true;
  121 |   }
  122 | 
  123 |   async expectSuccessToast() {
  124 |     await expect(this.successToast).toBeVisible();
  125 |   }
  126 | 
  127 |   async getLeaveRequests(): Promise<number> {
  128 |     await this.page.waitForLoadState('domcontentloaded');
  129 |     const count = await this.tableRows.count();
  130 |     return count;
  131 |   }
  132 | 
  133 |   async cancelLeaveRequest() {
  134 |     // Find the first leave request with a Cancel action button
  135 |     const cancelButton = this.page.locator('.oxd-table-body .oxd-table-row button', { hasText: 'Cancel' }).first();
  136 |     if (await cancelButton.isVisible({ timeout: 5000 }).catch(() => false)) {
  137 |       await cancelButton.click();
  138 |       await this.page.waitForLoadState('domcontentloaded');
  139 |     }
  140 |   }
  141 | 
  142 |   async expectEntitlementsVisible() {
  143 |     // Wait for either the table or a "No Records Found" message
  144 |     const table = this.page.locator('.oxd-table');
  145 |     const noRecords = this.page.locator('.orangehrm-horizontal-padding', { hasText: 'No Records Found' });
  146 | 
  147 |     // Either the table should be visible or we get a "no records" message
> 148 |     await expect(table.or(noRecords).first()).toBeVisible();
      |                                               ^ Error: expect(locator).toBeVisible() failed
  149 |   }
  150 | }
  151 | 
```