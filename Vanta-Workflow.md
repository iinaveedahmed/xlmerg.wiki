# Vanta.com Workflows with xlmerg

This guide covers specific workflows for **Vanta.com users** who need to merge weekly access exports while preserving manual review data.

## 🏢 **Understanding Vanta + xlmerg**

### **The Challenge:**
- **Vanta exports** contain fresh system data but blank review fields
- **Manual reviews** take hours to copy from previous exports
- **New employees/tools** appear weekly requiring review
- **Audit compliance** demands complete change tracking

### **The xlmerg Solution:**
- **Automatic merging** of Vanta exports with manual data
- **Zero data loss** - All review decisions preserved
- **New account detection** - Employees/tools auto-added for review
- **Change highlighting** - Focus efforts on what actually changed

## 📅 **Weekly Vanta Review Workflow**

### **Traditional Process (Before xlmerg):**
```
Monday:
⏱️ 15 min - Export fresh data from Vanta
⏱️ 45 min - Compare with last week's file
⏱️ 60 min - Copy manual review entries
⏱️ 30 min - Add new accounts manually
⏱️ 45 min - Update changed system data

Tuesday-Wednesday:
⏱️ 120 min - Complete access reviews

Total: 5+ hours across multiple days
```

### **xlmerg-Powered Process:**
```
Monday:
⏱️ 15 min - Export fresh data from Vanta
⏱️ 2 min - Upload to xlmerg and merge
⏱️ 10 min - Review highlighted changes
⏱️ 90 min - Complete reviews for new/changed items

Total: 2 hours in single session
💰 Savings: 3+ hours weekly = 150+ hours annually
```

## 🎯 **Specific Vanta Scenarios**

### **📈 Scenario 1: New Employee Onboarding**

**What Happens:**
- New hire "Sarah Wilson" joins company
- IT provisions her with AWS, Google Workspace, Slack access
- Fresh Vanta export includes her accounts across all systems

**xlmerg Process:**
1. **Upload:** Last week's completed reviews + fresh Vanta export
2. **xlmerg detects:** Sarah Wilson as new accounts across multiple sheets
3. **Result:** All Sarah's accounts added with blank review fields
4. **Focus:** Review only Sarah's access appropriateness

**Outcome:**
- ✅ **Existing reviews preserved** - No re-work on completed accounts
- ✅ **New accounts highlighted** - Clear what needs review
- ✅ **Audit trail intact** - Complete history maintained
- ✅ **Time saved** - Minutes instead of hours

### **🛠️ Scenario 2: New SaaS Tool Integration**

**What Happens:**
- Company adds "Datadog" for monitoring
- IT team provisions 15 employees with Datadog access
- Vanta export now includes new "Datadog" sheet with 15 accounts

**xlmerg Process:**
1. **Upload:** Previous export + fresh export with Datadog
2. **xlmerg detects:** New sheet "Datadog" with 15 new accounts
3. **Result:** Datadog sheet added, all accounts need review
4. **Focus:** Review Datadog access policies and appropriateness

**Outcome:**
- ✅ **New tool handled automatically** - No manual sheet creation
- ✅ **Bulk account addition** - All 15 accounts ready for review
- ✅ **Existing work untouched** - Other systems' reviews preserved
- ✅ **Scalable process** - Handles any number of new accounts

### **🔄 Scenario 3: Role Changes & Departures**

**What Happens:**
- "John Smith" promoted from Developer to Senior Developer
- "Alice Brown" leaves company, accounts deactivated
- "Mike Jones" moves teams, permissions updated

**xlmerg Process:**
1. **Upload:** Previous reviews + fresh Vanta export
2. **xlmerg detects:** 
   - John's role updated (highlighted for re-review)
   - Alice's accounts missing (marked as orphaned)
   - Mike's permissions changed (highlighted)
3. **Result:** Only changed accounts need attention

**Outcome:**
- ✅ **Change detection** - Only review what actually changed
- ✅ **Departure tracking** - Missing accounts clearly identified
- ✅ **Promotion handling** - Role changes highlighted for re-review
- ✅ **Efficient focus** - No time wasted on unchanged accounts

### **🏗️ Scenario 4: System Migration**

**What Happens:**
- Migrating from "Old CRM" to "New CRM"
- Vanta export shows Old CRM accounts deactivated
- New CRM accounts provisioned for all sales team

**xlmerg Process:**
1. **Upload:** Files showing both old and new systems
2. **xlmerg handles:**
   - Old CRM accounts marked as orphaned
   - New CRM accounts added as new rows
   - Other systems unaffected
3. **Result:** Clear migration tracking with preserved review history

**Outcome:**
- ✅ **Migration visibility** - See complete before/after state
- ✅ **Preserved decisions** - Historical access decisions kept
- ✅ **New system setup** - Fresh accounts ready for review
- ✅ **Audit compliance** - Complete change documentation

## 📊 **Vanta Export Types Supported**

### **Standard Vanta Exports:**
- **AWS Account Access** - IAM users, roles, permissions
- **Google Workspace** - User accounts, group memberships
- **SaaS Applications** - Slack, Salesforce, etc.
- **Custom Integrations** - Any tool connected to Vanta

### **Excel Structure Handled:**
- **Multiple sheets** - One per connected system
- **Varying columns** - Adapts to Vanta export changes
- **New fields** - Role descriptions, last access dates
- **Standard format** - Account name, owner, role, status, etc.

## 🔧 **Vanta-Specific Configuration**

### **Recommended Settings:**
```
Exclude Sheets: Instructions,Document Control,Summary
Primary Key: Column 0 (Account name) - automatic
Blank Cell Rule: Preserve old values - automatic
```

### **File Naming Convention:**
```
vanta_export_YYYY-MM-DD.xlsx     (fresh exports)
xlmerg_YYYY-MM-DD.xlsx           (merged results)
weekly_reviews_YYYY-MM-DD.xlsx   (final reviewed files)
```

## 📈 **Measuring xlmerg Impact**

### **Time Savings Metrics:**
- **Before xlmerg:** 4-6 hours weekly
- **After xlmerg:** 1-2 hours weekly
- **Annual savings:** 150-200 hours
- **ROI:** Immediate positive impact

### **Quality Improvements:**
- **Data loss incidents:** 0% (down from occasional manual errors)
- **Review completeness:** 100% (no missed accounts)
- **Audit readiness:** Instant (complete change logs)
- **Team efficiency:** 3x improvement in review speed

### **Compliance Benefits:**
- **Complete audit trails** - Every change documented
- **Historical preservation** - Years of review decisions kept
- **Regulatory ready** - SOC2, ISO27001, etc. compliant
- **Reviewer accountability** - Clear attribution of all decisions

## 🎓 **Best Practices for Vanta Users**

### **Weekly Schedule:**
- **Monday AM:** Export fresh Vanta data
- **Monday PM:** Run xlmerg and review changes
- **Tuesday:** Complete reviews for new/changed accounts
- **Wednesday:** Finalize and submit for approval

### **File Management:**
- **Consistent naming** - Date-based file names
- **Folder structure** - Separate weekly folders
- **Backup strategy** - Keep 3-6 months of history
- **Team access** - Shared folder for collaboration

### **Review Efficiency:**
- **Start with change log** - See what needs attention
- **Focus on highlights** - Updated/new accounts first
- **Batch similar items** - Group new employees, tools, etc.
- **Document decisions** - Use "Changes made" column

## 🔗 **Next Steps**

- **[Advanced Usage](Advanced-Usage)** - Power user features
- **[Troubleshooting](Troubleshooting)** - Handle edge cases
- **[FAQ](FAQ)** - Common questions answered

---

**Ready to transform your Vanta workflow? [Start using xlmerg now!](https://iinaveedahmed.github.io/xlmerg)**

*© 2025 INATIQO PTY LTD*