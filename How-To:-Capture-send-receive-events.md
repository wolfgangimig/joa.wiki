When a mail is sent, Outlook fires the event [ItemSend](https://msdn.microsoft.com/EN-US/library/office/ff865076.aspx) which is defined in the interface `ApplicationEvents_11`. Class `OutlookAddin` is already registered with this interface and implements an empty default implementation for this event. Thus, in order to capture the `ItemSend` event, you only need to overload the default implementation in your Addin class.


	@Override
	public void onItemSend(IDispatch item, ByRef<Boolean> cancel) throws ComException {
		if (item.is(MailItem.class)) {
			MailItem mailItem = Dispatch.as(item, MailItem.class);
			System.out.println("sent mail, subject=" + mailItem.getSubject());
		}
	}


For each received mail, Outlook fires the event [NewMailEx](https://msdn.microsoft.com/EN-US/library/office/ff863686.aspx). 