
**Creating the Previous and Next Buttons (TEST) **

Our test for implementing the Previous and Next buttons :

inside the TikTokViewer.spec.js

 it('should render a button', () => {
    expect(wrapper.find('button.previous').length).toEqual(1);
  })

  it('should render a button', () => {
    expect(wrapper.find('button.next').length).toEqual(1);
  })



