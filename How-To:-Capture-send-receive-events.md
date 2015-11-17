When a mail is sent, Outlook fires the event [ItemSend](https://msdn.microsoft.com/EN-US/library/office/ff865076.aspx) which is defined in the interface `ApplicationEvents_11`. Class `OutlookAddin` is already registered with this interface and implements an empty default implementation for this event. Thus, in order to capture the `ItemSend` event, you only need to overload the default implementation in your Addin class. Capturing the [NewMailEx](https://msdn.microsoft.com/EN-US/library/office/ff863686.aspx), which is called for each received mail, works the same.

### Example for ItemSend


	@Override
	public void onItemSend(IDispatch item, ByRef<Boolean> cancel) throws ComException {
		if (item.is(MailItem.class)) {
			MailItem mailItem = Dispatch.as(item, MailItem.class);
			System.out.println("sent mail, subject=" + mailItem.getSubject());
		}
	}


### Example for NewMailEx

	@Override
	public void onNewMailEx(String EntryID) throws ComException {
		IDispatch item = getApplication().getSession().GetItemFromID(EntryID, Missing.Value);
		if (item != null && item.is(MailItem.class)) {
			MailItem mailItem = Dispatch.as(item, MailItem.class);
			System.out.println("received mail, subject=" + mailItem.getSubject());
		}
	}
