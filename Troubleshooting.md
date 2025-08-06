# Troubleshooting Guide

Common issues and solutions for xlmerg users, with specific guidance for Vanta.com workflows.

## 🚨 **File Upload Issues**

### **Problem: Files Won't Upload**

**Symptoms:**
- Drag & drop doesn't work
- Click upload does nothing
- Error messages about file format

**Solutions:**
1. **Check file format:**
   ```
   ✅ Supported: .xlsx, .xls
   ❌ Not supported: .csv, .txt, .pdf
   ```

2. **Verify file size:**
   ```
   ✅ Recommended: Under 10MB
   ⚠️ Limit: 50MB maximum
   ❌ Too large: Over 50MB
   ```

3. **Browser troubleshooting:**
   - **Refresh page** and try again
   - **Clear browser cache** (Ctrl+F5)
   - **Try different browser** (Chrome recommended)
   - **Disable browser extensions** temporarily

4. **File integrity check:**
   - **Open file in Excel** to verify it's not corrupted
   - **Re-export from Vanta** if file seems damaged
   - **Check file permissions** (not read-only)

### **Problem: Upload Shows Success But No Data**

**Symptoms:**
- Green checkmark appears
- Merge button stays disabled
- No error messages

**Solutions:**
1. **Check file structure:**
   ```
   ✅ Has data in first column (Account name)
   ✅ Contains actual data rows (not just headers)
   ✅ Account names are text, not blank
   ```

2. **Verify both files uploaded:**
   - Both upload areas show green checkmarks
   - File names displayed correctly
   - Try uploading files in different order

## 🔄 **Merge Process Issues**

### **Problem: Merge Fails with JavaScript Error**

**Symptoms:**
- Progress bar stops
- Browser console shows errors
- Process doesn't complete

**Solutions:**
1. **Browser compatibility:**
   ```
   ✅ Chrome 80+ (Recommended)
   ✅ Firefox 75+
   ✅ Safari 13+
   ✅ Edge 80+
   ❌ Internet Explorer (not supported)
   ```

2. **Memory issues:**
   - **Close other browser tabs**
   - **Restart browser** and try again
   - **Use smaller test files** first
   - **Upgrade browser** to latest version

3. **File-specific issues:**
   - **Check for special characters** in sheet names
   - **Verify data consistency** (no mixed data types in key column)
   - **Remove password protection** from Excel files

### **Problem: Merge Completes But Results Look Wrong**

**Symptoms:**
- Data appears in wrong columns
- Manual reviews missing
- New accounts not added

**Solutions:**
1. **Verify file structure:**
   ```
   Old File Structure:
   Column A: Account name (must match new file)
   Column B-N: Various data fields
   Review columns: Access appropriate?, Review conducted by, etc.
   
   New File Structure:
   Column A: Account name (same as old file)
   Column B-P: System data (may include new columns)
   Review columns: Usually blank
   ```

2. **Check account name consistency:**
   ```
   ✅ Good: "john.smith@company.com"
   ✅ Good: "John Smith"
   ❌ Problem: "john.smith" vs "John Smith"
   ❌ Problem: Extra spaces or special characters
   ```

3. **Review excluded sheets:**
   - Check if important sheets are in exclude list
   - Remove sheets from exclude list if needed
   - Verify sheet names match exactly

## 📊 **Vanta-Specific Issues**

### **Problem: New Vanta Accounts Not Appearing**

**Symptoms:**
- Fresh Vanta export processed
- No new accounts in merge results
- Change log shows no new rows

**Solutions:**
1. **Verify Vanta export timing:**
   - **Recent export** - Ensure it's actually fresh data
   - **Account provisioning** - New accounts may take time to appear
   - **Vanta sync** - Check if Vanta has synced with all systems

2. **Check account naming:**
   ```
   Old file: "john.smith"
   New file: "John Smith"
   Problem: Case sensitivity causing mismatch
   Solution: Standardize naming in source systems
   ```

### **Problem: Manual Reviews Disappearing**

**Symptoms:**
- Previous manual reviews not in merged file
- Review columns appear blank
- Loss of "Review conducted by" data

**Solutions:**
1. **Verify old file contains reviews:**
   - Open old file directly in Excel
   - Check review columns have actual data
   - Ensure data isn't in unexpected columns

2. **Check column mapping:**
   - Review columns must have same names in both files
   - Check for typos in column headers
   - Verify manual data isn't in excluded sheets

## 🔧 **Performance Issues**

### **Problem: Slow Processing or Browser Freezing**

**Symptoms:**
- Progress bar stuck
- Browser becomes unresponsive
- Process takes over 5 minutes

**Solutions:**
1. **File optimization:**
   - **Remove unnecessary sheets** before upload
   - **Delete empty rows** at bottom of sheets
   - **Clean up formatting** (remove excessive styling)

2. **Browser optimization:**
   - **Close other applications**
   - **Use Chrome** for best performance
   - **Increase browser memory** (close other tabs)
   - **Try smaller test files** first

3. **File size reduction:**
   ```
   Large file strategies:
   - Process one sheet at a time
   - Remove old historical data
   - Archive completed reviews separately
   - Use Vanta filtering before export
   ```

## 🛠️ **Advanced Troubleshooting**

### **Problem: Column Mapping Issues**

**Symptoms:**
- Data appears in wrong columns after merge
- New columns not properly integrated
- Manual data mixed with system data

**Solutions:**
1. **Manual column verification:**
   ```bash
   # Check column names in both files
   Old file headers: Account name, Account owner, Role, ...
   New file headers: Account name, Account owner, Role, Role description, ...
   
   # xlmerg should map by name automatically
   # If mapping fails, check for:
   - Extra spaces in column names
   - Special characters or encoding issues
   - Different capitalization
   ```

2. **Header standardization:**
   - **Consistent naming** across all exports
   - **Remove special characters** from column names
   - **Standardize spacing** (single spaces only)

### **Problem: Orphaned Rows Not Handled Correctly**

**Symptoms:**
- Accounts from old file missing entirely
- Expected orphaned rows not at bottom
- Change log doesn't show orphaned accounts

**Solutions:**
1. **Account key verification:**
   - Ensure first column contains unique account identifiers
   - Check for duplicate account names
   - Verify account names aren't truncated

2. **Manual orphan check:**
   ```
   Process:
   1. Compare account lists manually
   2. Verify expected orphans are in old file
   3. Check if accounts renamed in new file
   4. Review xlmerg change log for orphan entries
   ```

## 📱 **Browser & Environment Issues**

### **Problem: Tool Doesn't Load Properly**

**Symptoms:**
- Blank white page
- Missing upload areas
- JavaScript errors in console

**Solutions:**
1. **Browser requirements:**
   - **Update browser** to latest version
   - **Enable JavaScript** in browser settings
   - **Allow local file access** (usually default)

2. **Network issues:**
   - **Disable VPN** temporarily
   - **Check corporate firewall** settings
   - **Use local copy** of index.html

3. **Extension conflicts:**
   - **Disable ad blockers** temporarily
   - **Turn off privacy extensions**
   - **Use incognito/private mode**

## 🔍 **Data Validation Issues**

### **Problem: Unexpected Results in Merged File**

**Symptoms:**
- Statistics don't match expectations
- Important data seems missing
- Change log shows unexpected entries

**Solutions:**
1. **Pre-merge validation:**
   ```
   Checklist:
   [ ] Both files open properly in Excel
   [ ] Account names consistent between files
   [ ] Expected new accounts in new file
   [ ] Manual review data in old file
   [ ] No password protection on files
   ```

2. **Post-merge validation:**
   ```
   Verification steps:
   [ ] Total row count makes sense
   [ ] Spot-check preserved manual reviews
   [ ] Verify new accounts added correctly
   [ ] Check system data updated properly
   [ ] Review change log for accuracy
   ```

## 📧 **Getting Help**

### **Before Reporting Issues:**
1. **Try basic troubleshooting** from this guide
2. **Test with smaller files** to isolate the problem
3. **Check browser console** for specific error messages
4. **Verify file format and structure**

### **When Reporting Issues:**
Include this information:
- **Browser version** and operating system
- **File sizes** and number of sheets
- **Error messages** (copy exact text)
- **Steps to reproduce** the problem
- **Expected vs actual results**

### **Support Channels:**
- **🐛 Bug Reports:** [GitHub Issues](https://github.com/iinaveedahmed/xlmerg/issues)
- **💬 Questions:** [GitHub Discussions](https://github.com/iinaveedahmed/xlmerg/discussions)
- **📖 Documentation:** [Wiki Pages](https://github.com/iinaveedahmed/xlmerg/wiki)

## 🔧 **Emergency Workarounds**

### **If xlmerg Isn't Working:**

**Temporary Manual Process:**
1. **Open both files** in Excel side by side
2. **Copy new accounts** from new file manually
3. **Update system data** columns from new file
4. **Preserve manual columns** from old file
5. **Document process** for future reference

**Alternative Tools:**
- **Excel Power Query** - For advanced Excel users
- **Python pandas** - For developers
- **Google Sheets** - For cloud-based processing

### **Quick Recovery:**
If something goes wrong:
1. **Keep original files** - Never overwrite source data
2. **Re-export from Vanta** - Get fresh copy if needed
3. **Use backup files** - Previous week's completed reviews
4. **Document the issue** - Help improve xlmerg

---

**Still stuck?** [Create a GitHub issue](https://github.com/iinaveedahmed/xlmerg/issues) with detailed information about your problem.