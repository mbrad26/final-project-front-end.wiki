
**Creating the Previous and Next Buttons **

Our test for implementing the Previous and Next buttons :

inside the TikTokViewer.spec.js

 it('should render a button', () => {
    expect(wrapper.find('button.previous').length).toEqual(1);
  })

  it('should render a button', () => {
    expect(wrapper.find('button.next').length).toEqual(1);
  })

We then implemented them in the TikTokViewer.jsx file like so : 

  render = () => {
    return (
      <div className="tik-tok-viewer" data-cy="tik-tok">
        {this.state.title}
        {this.state.html}
        <button className="previous">Previous</button>
        <button className="next">Next</button>
      </div>
    );
  };
}


